# FastAPI MCP Agent Integration

This project demonstrates how to integrate a FastAPI server with an MCP agent, registering tools for orchestration.

## Features
- FastAPI server for REST endpoints
- MCP agent orchestration with VectorDB, LLM, and Storage tools

## Getting Started

1. Install dependencies:
   
   pip install -r requirements.txt
   
2. Run the server:

   uvicorn main:app --reload


3. MCP agent starts automatically on FastAPI startup.

## Project Structure
- `main.py`: FastAPI server entry point
- `mcp_agent.py`: MCP agent setup and orchestration
- `tools/`: Custom tool implementations

## Endpoints
- `/`: Health check endpoint

## License
MIT

3. How to Update on GitHub
Step-by-step:

1. Create a new repository on GitHub (e.g., "fastapi-mcp-agent").
2. Clone the repository to your local machine:
     git clone https://github.com/your-username/fastapi-mcp-agent.git
   
3. Copy your project files (main.py, mcp_agent.py, requirements.txt, README.md, and tools folder) into the cloned directory.
4. Open a terminal in the project directory and run:
    git add .
    git commit -m "Initial commit: FastAPI + MCP agent integration"
    git push origin main
5. Your code and documentation will be updated on GitHub.
