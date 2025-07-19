# Welcome to the Gen AI Bot Wiki!

Welcome! This wiki serves as the complete knowledge base for the Gen AI Discord Bot, a multi-modal assistant with a persistent, dual-database memory and advanced tool-use capabilities.

This project is designed to be a highly customizable and powerful framework for creating a context-aware AI companion. Whether you're looking to run the bot as-is, customize its personality, or extend its core functionality, this documentation is your starting point.

---

## Getting Started

If you are a new user looking to install and run the bot for the first time, your journey should begin with the primary `README.md` file in the repository. It contains the full step-by-step setup and installation guide.

* **[Main Installation Guide (README)](https://github.com/madcadaver/dbot/blob/main/README.md)**

---

## Navigating the Documentation

Our documentation is broken down into several key areas to help you find what you need quickly.

### Full Project Breakdown

These sections provide a deep dive into every aspect of the project, from high-level concepts to the code itself.

* **[Part 1: High-Level Architecture](./1.-High‐Level-Architecture)**
    * *A look at the big picture: how the services (Docker, Neo4j, Milvus) work together and the overall data flow.*

* **[Part 2: Core Python Modules Deep Dive](./2.-Core-Python-Modules)**
    * *For developers wanting to understand the code. A detailed explanation of each Python module's role and logic.*

* **[Part 3: The Bot's Memory (Databases)](./3.-The-Bot's-Memory)**
    * *An essential guide to the bot's memory, explaining the Neo4j graph schema and the Milvus vector store.*

* **[Part 4: Customization Guide](./4.-Customization)**
    * *Learn how to change Gen's personality, add new tools, and configure models without editing core logic.*

* **[Part 5: Deployment & Management](./5.-Deployment-&-Management)**
    * *Practical guides for running, managing, and troubleshooting the bot and its services using Docker Compose.*

### Key Configuration Reference

For a quick reference on how to configure the application, see the complete table of all supported environment variables.

* **[Environment Variable Reference](./Configuration-Reference.md)**