This part of the documentation provides a detailed look into the main Python scripts that power the Gen AI bot. Each file is broken down by its responsibilities, key classes, and methods.

---

## `main.py` - The Application Entrypoint

This script is the heart of the application. It initializes the bot, connects all the manager modules, and contains the primary event loop that listens for and handles Discord messages.

* **Key Class**: `DiscordBot(discord.Client)`
    * **`__init__(self)`**: The constructor is where the entire application is wired together. It creates instances of all the major manager classes (`Neo4jManager`, `UserProfileManager`, `ConversationManager`, etc.) and passes them to each other as needed. This dependency injection makes the system modular.
    * **`on_ready(self)`**: This event handler fires once the bot successfully connects to Discord. Its primary jobs are to cache the bot's own user ID and to build a map of all server channels it can see, which is crucial for the `HistoryManager`.
    * **`on_message(self, message)`**: This is the most important event handler. When a message comes in, this function performs these critical initial steps:
        1.  It ignores messages from other bots or from itself.
        2.  It puts the valid message into an `asyncio.Queue`. This is a vital design pattern to prevent race conditions and ensure that interactions are processed one at a time, from start to finish.
        3.  It kicks off the queue processing task, `_process_message_queue`.
    * **`_process_message_queue(self)`**: This function runs in a loop as long as there are messages in the queue. It takes a message, checks if the bot was mentioned or replied to, and if so, it calls `ConversationManager.generate_response()` to begin the main thought process.

---

## `conversation.py` - The Interaction Orchestrator

This module acts as the central coordinator for handling a single conversation turn. It doesn't have much logic of its own but is responsible for calling other components in the correct order.

* **Key Class**: `ConversationManager`
    * **`__init__(self)`**: Initializes with instances of all the other managers it needs to orchestrate, including the `ThoughtProcessor` and `HistoryManager`.
    * **`generate_response(self, message)`**: This is the main method called by `main.py`. It's a long-running task that represents the entire "thinking" process for one message.
        1.  It first calls `HistoryManager.build_llm_history()` to get context.
        2.  It then enters a loop, repeatedly calling `ThoughtProcessor.get_next_decision()`.
        3.  If the decision is a tool call, it calls `ThoughtProcessor.execute_tool()` and feeds the result back into the loop.
        4.  This continues until the LLM decides to `respond_to_user`, at which point the loop breaks and the final text/files are sent to Discord.
    * **`store_message_for_context(self, message)`**: A helper method to abstract the process of logging a message (both user's and bot's) into the Neo4j database.

---

## `thought_processor.py` - The Bot's "Brain"

This module is responsible for all direct interactions with the LLM. It constructs the prompts, interprets the LLM's decisions, and executes the tools.

* **Key Class**: `ThoughtProcessor`
    * **`get_next_decision(...)`**: This method assembles the final, complex prompt that is sent to the LLM. It intelligently combines the system prompt (personality), long-term memory, short-term history, the current user message, and a description of all available tools.
    * **`execute_tool(...)`**: This acts as a router. When the LLM decides to use a tool (e.g., `"name": "generate_image"`), this method calls the appropriate function from the relevant manager (e.g., `MediaManager.generate_image_from_localai()`).
    * **`_call_localai_llm(...)`**: A private helper method that handles the raw `aiohttp` request to the LocalAI endpoint, including authentication and error handling.

---

## `history_manager.py` - The Memory Curator

This module is responsible for retrieving and formatting the conversational history that gives the bot its context.

* **Key Class**: `HistoryManager`
    * **`build_llm_history(...)`**: This is the primary public method. It performs a multi-step fetch to gather the most relevant context within a limited token budget:
        1.  It identifies "priority" channels (the current channel, the user's DMs).
        2.  It fetches recent messages from these channels from **Neo4j**.
        3.  If the token count is still low, it expands its search to other public channels or goes further back in time.
        4.  It formats each message with speaker aliases, channel names, and timestamps to give the LLM maximum context.

---

## Database & Utility Modules

* **`knowledge_graph.py` (`Neo4jManager`)**: This class handles all **Cypher queries** to the Neo4j database. It contains methods like `create_user`, `create_message_node`, and `get_messages_from_channels`. It's the sole interface for the application's structured memory.

* **`database_manager.py` (`DatabaseManager`)**: This class handles all interactions with the **Milvus** vector database. It connects to the database, creates the "Everything" collection schema, and provides methods for inserting new text embeddings and performing semantic searches.

* **`embeddings.py`**: A small utility file with a single crucial function, `generate_embedding`. This function takes a string of text and calls the configured embeddings model via a LocalAI endpoint to turn the text into a numerical vector.

* **`media_manager.py` (`MediaManager`)**: Manages all things media. It has methods to call the vision model for image analysis and the image generation model (Stable Diffusion or ComfyUI) to create new images.

* **`web_search.py` (`WebSearchManager`)**: Contains the logic to query a SearXNG instance for web search results, fetch the content of the top URL, and use an LLM to extract key facts from the page content.

* **`user_profiles.py` (`UserProfileManager`)**: A manager focused specifically on user data. It's the primary interface for getting and setting user aliases, which are stored in the Neo4j `User` nodes.

* **`capabilities.py`**: This is not a class but a single function, `get_tool_schemas()`, which returns a static, JSON-formatted list of all the tools the bot can use. This schema is given to the LLM so it knows what functions are available and what arguments they require.

* **`tinygen_controller.py` (`TinyGenController`)**: An API client that communicates with an external "TinyGen" service. This is used to offload complex, potentially long-running tasks like processing and structuring new knowledge from text, keeping the main bot application responsive.