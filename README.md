<div align="center">
  <img src="./images/image.png" alt="Code Claw Logo" width="120" />
  <h1>Code Claw</h1>
  <p><b>Your completely private, full-stack, and highly extensible Generative AI interface.</b></p>
</div>

<br />

Code Claw is a desktop and enterprise RAG (Retrieval-Augmented Generation) AI platform that turns your data, documents, and workflows into highly-intelligent chat agents. 

![Code Claw Interface](./images/1775206643751.png)

## 🌟 Key Features

* **Complete Privacy**: Run everything locally. Your data and chats remain firmly on your host machine.
* **LLM Agnostic**: Out-of-the-box support for the best AI models including **Groq, LMStudio, and Ollama**.
* **Vector Embeddings**: Native LanceDB integration to memorize, index, and query your largest codebases and documents near-instantly.
* **Multi-User Capabilities**: Built-in Admin protection, password-guarded logins, and isolated Workspaces to share environments effectively.
* **Agent Skills**: Dynamically route LLM inputs to search the web (DuckDuckGo/Tavily) or browse your file system through integrated Agent invocations (`@agent`).

## 🚀 Getting Started (Docker)

To spin up a fully isolated instance of Code Claw using Docker:

```bash
# 1. Navigate into the docker configuration folder
cd docker

# 2. Build and start the container
docker compose up -d --build
```

Then, visit `http://localhost:3001` in your browser.

> **Note for Windows Users:** Please ensure Docker Desktop is running. Occasional Docker 500 API errors can be solved by right-clicking the Docker tray icon and selecting "Restart".

## 🛠 Documentation & Setup

A comprehensive view of System Prompts, Agent Configurations, and advanced administrative tools can be accessed natively via the **Settings (Wrench)** menu inside the application interface.

## 🤝 Contribution & License
This is a privately maintained and completely rebranded version curated specifically for enterprise automation needs.
