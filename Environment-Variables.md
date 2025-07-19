This file provides a complete reference for all environment variables actively used by the Python application code. These variables should be defined in the `.env` file in the project's root directory.

---

### Core Application

These variables control the main bot application and its connection to Discord.

| **Variable** | **Description** | **Default Value** | **Required?** |
| :--- | :--- | :--- | :---: |
| `DISCORD_TOKEN` | Your unique Discord bot token. | *none* | Yes |
| `TIMEZONE` | The local timezone for logging and date formatting (e.g., `America/New_York`). | `UTC` | No |
| `LOG_LEVEL` | Sets the logging level for the application (`DEBUG`, `INFO`, `WARNING`, `ERROR`). | `INFO` | No |
| `BOT_USER_ID` | The bot's own Discord ID. (This is usually detected automatically at runtime). | *none* | No |

---

### Database & Memory

These variables configure the connections to the Neo4j and Milvus databases that form the bot's memory.

| **Variable** | **Description** | **Default Value** | **Required?** |
| :--- | :--- | :--- | :---: |
| `NEO4J_URI` | The connection URI for the Neo4j database service. | `bolt://neo4j:7687` | No |
| `NEO4J_USER` | The username for the Neo4j database. | `neo4j` | No |
| `NEO4J_PASSWORD` | The password for the Neo4j database. | `password` | No |
| `RESET_MDB` | If `true`, completely wipes the Milvus vector database on the next startup. | `false` | No |

---

### LLM & AI Services

This section defines the endpoints and models for all external AI services.

| **Variable** | **Description** | **Default Value** | **Required?** |
| :--- | :--- | :--- | :---: |
| `LOCALAI_URL` | The URL for your primary LocalAI instance for LLM requests. | `http://localhost:8080` | No |
| `LOCALAI_API_KEY` | The API key for the primary LocalAI instance, if needed. | *none* | No |
| `MODEL_NAME` | The specific model to use for chat and reasoning (e.g., `gpt-4`). | `gpt-4` | No |
| `EMBEDDINGS_MODEL` | The model to use for generating text embeddings on the primary instance. | `all-MiniLM-L6-v2` | No |
| `RERANK_MODEL` | The model used to rerank web search results for relevance. | `jina-reranker-v1-base-en` | No |
| `VL_MODEL` | The Vision-Language model for analyzing images (e.g., `moondream2`). | `moondream2` | No |
| `LOCALAI_2_URL` | The URL for a secondary LocalAI instance (for offloading tasks). | *none* | No |
| `LOCALAI_2_API_KEY` | The API key for the secondary LocalAI instance. | *none* | No |
| `EMBEDDINGS_2_MODEL` | The embeddings model to use on the secondary instance. | `all-MiniLM-L6-v2` | No |
| `SEARXNG_URL` | The URL for your self-hosted SearXNG search engine instance. | `http://10.0.1.201:8686` | No |
| `TINYGEN_API_URL` | The URL for the external TinyGen service API. | *none* | No |
| `TOKENIZER_MODEL_PATH` | The local path to the SentencePiece tokenizer model file. | `models/tokenizer.model` | No |

---

### Behavior & Performance

These variables control the bot's behavior, performance, and resource usage.

| **Variable** | **Description** | **Default Value** | **Required?** |
| :--- | :--- | :--- | :---: |
| `LLM_TEMPERATURE` | The creativity/randomness of the LLM's responses (0.0 to 2.0). | `0.7` | No |
| `LLM_MAX_CONTEXT_TOKENS` | The maximum token limit for the LLM's context window. | `8192` | No |
| `LLM_MAX_OUTPUT_TOKENS` | The maximum number of tokens the LLM can generate in a response. | `2048` | No |
| `LOCALAI_TIMEOUT_SECONDS` | The timeout in seconds for waiting for a response from LocalAI. | `120` | No |
| `HISTORY_PRIMARY_FETCH_LIMIT` | Max number of messages to fetch for primary history context. | `30` | No |
| `HISTORY_MAX_TURNS` | Max number of conversational turns to include in the history. | `20` | No |
| `MINIMUM_BUDGET_FOR_HISTORY_TOKENS` | The minimum token budget required to even attempt to build history. | `500` | No |

---

### Image Generation

These variables control the image generation capabilities of the bot.

| **Variable** | **Description** | **Default Value** | **Required?** |
| :--- | :--- | :--- | :---: |
| `SD_MODELL` | The name of the Stable Diffusion model to use for image generation. | `stablediffusion` | No |
| `IMAGE_SIZE` | Default image resolution (e.g., `768x768`). | `768x768` | No |
| `MAX_IMAGE_SIZE` | The maximum resolution allowed for image generation. | `1280` | No |
| `IMAGE_N` | The default number of images to generate per prompt. | `2` | No |
| `IMAGE_STEPS` | Default number of inference steps for image generation. | `40` | No |
| `IMAGE_CFG_SCALE` | Default CFG scale (prompt adherence) for images. | `6.5` | No |
| `COMFY_URL` | If set, uses ComfyUI for image generation instead of the standard LocalAI endpoint. | *none* | No |
| `WFLOW` | The filename of the default ComfyUI workflow JSON file (e.g., `flux.json`). | *none* | No |
| `WFLOW_IL` | The filename of the ComfyUI workflow to use for anime-style images (e.g., `illustrious.json`). | *none* | No |