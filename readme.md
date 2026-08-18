# Agentic RAG Project

This project is a small end-to-end agentic retrieval-augmented generation (RAG) demo built with CrewAI, Azure OpenAI, Tavily web search, and a PDF search workflow. It routes each user question to the most relevant source and then answers using grounded retrieval evidence.

## What it does

The notebook in this repository demonstrates an agentic workflow where:

- a router agent decides whether a question should be answered from the provided research paper or the web
- a retriever agent uses a PDF search tool when the answer should come from the Transformer paper
- a Tavily-based web search is used for current or external information
- the result is returned as a structured answer with a routing trace

This is useful for cases where a system needs to choose between domain-specific internal documents and live external knowledge.

## Tech stack

- Python
- Jupyter Notebook
- CrewAI
- Azure OpenAI
- Tavily Search
- LangChain Community
- ChromaDB-backed vector search via PDFSearchTool

## Project structure

- `main.ipynb` — the main notebook containing the agent setup, tools, routing logic, and example queries
- `knowledge/` — research document(s) used for PDF retrieval
- `tests/` — project test area
- `.env` — local environment variables for API keys and Azure settings (gitignored)
- `readme.md` — project overview and setup instructions

## Prerequisites

Before running the project, make sure you have:

- Python 3.10 or newer
- An Azure OpenAI resource with an API key and endpoint
- A model deployment for chat inference
- A model deployment for embeddings
- A Tavily API key
- Jupyter or VS Code notebook support

## Environment variables

Create a local `.env` file in the project root with values like:

```env
TAVILY_API_KEY=your_tavily_api_key
AZURE_OPENAI_API_KEY=your_azure_openai_key
AZURE_OPENAI_ENDPOINT=https://your-resource-name.services.ai.azure.com/
AZURE_OPENAI_CHAT_DEPLOYMENT=gpt-5-mini-1
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=text-embedding-3-small
```

> Never commit the `.env` file. It is already included in `.gitignore`.

## Setup

From the project root:

```bash
python -m venv venv
source venv/bin/activate
# On Windows:
# venv\Scripts\activate
pip install --upgrade pip
pip install crewai crewai-tools langchain-community python-dotenv openai jupyter
```

If you use a requirements file in your environment, install from that instead.

## Run the demo

Open the notebook and run all cells in `main.ipynb`.

You can then call the agent workflow directly in a notebook cell like this:

```python
result = await agentic_rag(
    "What is self-attention according to the Transformer paper?"
)

print(result)
```

Example queries include:

- "What is self-attention according to the Transformer paper?"
- "What are the latest developments in transformer models in 2026?"

## Notes

- The router is designed to classify questions as either `PDF` or `WEB`.
- `PDF` questions use the provided research paper as the grounding source.
- `WEB` questions rely on live information from Tavily.
- This project is intended as a demonstration of agentic RAG behavior and source routing.

## License

This project does not currently declare a license. If you plan to share it publicly, add an appropriate open-source license before publishing.
