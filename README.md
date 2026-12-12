# Campus Mart Assistant

- Name: Rakshanda Ijaz
- Roll number: YOUR ROLL NUMBER
- Class: YOUR CLASS

An AI agent that answers store-policy questions with RAG (`search_policy`) and
stock or price questions with an MCP tool (`check_stock`). If neither has the
answer, it says it does not know.

## Run

    pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama
    ollama pull nomic-embed-text
    ollama pull qwen3.5:4b
    python agent.py

Output screenshots are in `screenshots/`.
