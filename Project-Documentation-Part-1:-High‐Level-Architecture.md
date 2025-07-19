Welcome to the first part of the documentation for the Gen AI Discord Bot. This section provides a high-level overview of the project's architecture and the flow of data through its various components.

---

## System Architecture Overview 🗺️

This project is not a single application but a **microservice ecosystem** orchestrated by Docker Compose. Each service has a distinct role and communicates with the others over a shared Docker network.

* **Discord Bot (`dbot` service)**: This is the "frontend" of the system, written in Python with `discord.py`. It's responsible for connecting to the Discord gateway, receiving messages, and sending responses. It acts as the central coordinator, delegating tasks to other backend services.

* **Large Language Model (LLM)**: This is the "brain." While not defined as a service in the `docker-compose.yml`, the bot communicates with an external LLM (like a LocalAI instance). It's responsible for natural language understanding, decision-making (e.g., choosing a tool), and generating human-like text.

* **Neo4j (`neo4j` service)**: This is the bot's **structured memory**. It's a graph database that stores explicit relationships between entities. For example, it knows that a specific `User` node `:SENT_MESSAGE` a `Message` node, which is `:PART_OF_INTERACTION` an `Interaction` node. This provides perfect, recallable memory of "who did what when."

* **Milvus (`milvus-standalone` service)**: This is the bot's **semantic memory**. It's a vector database that stores numerical representations (embeddings) of text. This allows the bot to find information based on meaning and context, not just keywords. For example, it can find memories related to "sadness" even if the word "sad" was never used.

* **Docker & Docker Compose**: These are the foundation of the project. Docker containerizes each service, ensuring it has all its dependencies. Docker Compose defines how these containers run and communicate with each other, making the entire complex system easy to start and stop with a single command.

---

## Core Data & Logic Flow ➡️

Understanding the flow of data is key to understanding the bot. Here is the life cycle of a single user interaction:

1.  **Message Received**: A user mentions or replies to the bot in Discord. The `main.py` script receives the message object.

2.  **Queue & Log**: The message is immediately placed into an `asyncio.Queue` to ensure sequential processing. Simultaneously, it's logged as a `Message` node in the **Neo4j** database.

3.  **Context Assembly**: The `HistoryManager` is triggered. It queries **Neo4j** for recent messages (short-term memory) and **Milvus** for relevant historical context (long-term memory).

4.  **Prompt Construction**: The `ThoughtProcessor` takes the user's message, the assembled history, the bot's personality profile, and a list of available tools (from `capabilities.py`) and combines them into a single, complex prompt for the LLM.

5.  **LLM Decision**: The LLM analyzes the prompt and makes a decision. It outputs a JSON object specifying one of two paths:
    * **Tool Call**: The bot needs to perform an action (e.g., `perform_web_search`). The JSON contains the tool name and arguments.
    * **Direct Response**: The bot should respond directly with text. The JSON contains the `respond_to_user` tool call.

6.  **Execution Loop**:
    * If a tool was chosen, the bot executes it (e.g., calls the `MediaManager` to generate an image).
    * The *result* of that tool is then added to the conversation history, and the process **loops back to Step 4**. A new prompt is constructed with this new information, and the LLM makes another decision.
    * This loop continues until the LLM decides to use the `respond_to_user` tool.

7.  **Final Response**: The text and any files (like generated images) are sent back to the user in Discord via the `ConversationManager`. This final response from the bot is also logged as a `Message` node in Neo4j, completing the interaction loop.