# Multi-Agent System Using LangGraph Supervisor

## Overview

This project demonstrates a multi-agent AI system using **LangGraph Supervisor, LangChain and OpenAI**. It implements a supervisor-based architecture where a central supervisor coordinates specialised AI agents to handle research and mathematical tasks.

The system uses a research agent for web searches and a mathematics agent for calculations, demonstrating task delegation and collaboration between AI agents.

## Technologies Used

- Python
- LangGraph
- LangGraph Supervisor
- LangChain
- OpenAI GPT-4o-mini
- DuckDuckGo Search
- Google Colab

## Key Features

1. **Supervisor Agent** – Coordinates multiple specialised agents and delegates tasks.
2. **Research Agent** – Searches the web using DuckDuckGo.
3. **Math Agent** – Performs mathematical operations using custom Python tools.
4. **Tool Integration** – Connects external search and mathematical functions to AI agents.
5. **Task Delegation** – Routes user requests to the appropriate specialised agent.
6. **Multi-Agent Collaboration** – Combines the capabilities of different agents within one workflow.

## Architecture

```text
              User Query
                  |
                  v
           Supervisor Agent
                  |
          Task Delegation
             /       \
            /         \
           v           v
     Research Agent  Math Agent
           |           |
           v           v
      Web Search    Add / Multiply
           |           |
           \           /
            \         /
             v       v
          Supervisor
                |
                v
          Final Response
```

## Specialised Agents

| Agent | Responsibility | Tools |
|---|---|---|
| Research Expert | Researches topics and retrieves web information | DuckDuckGo Search |
| Math Expert | Performs mathematical calculations | Add, Multiply |
| Supervisor | Analyses requests and delegates tasks | Agent coordination |

## Installation and Setup

### 1. Install dependencies

```bash
pip install -U langgraph-supervisor langchain-openai langchain langchain-community duckduckgo-search
```

### 2. Configure OpenAI API Key

Set your API key as an environment variable instead of hardcoding it.

```python
import os
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-4o-mini",
    temperature=0,
    api_key=os.environ["OPENAI_API_KEY"]
)
```

### 3. Run the notebook

Open the notebook in Google Colab or a compatible Python environment and execute the cells sequentially.

## Example Queries

**Research Query:**
```text
What is quantum computing?
```

The supervisor delegates this request to the Research Agent.

**Combined Research and Mathematics Query:**
```text
What is the weather in Delhi today?
Multiply the temperature by 2 and add 5.
```

The supervisor can delegate the research and mathematical tasks to their respective agents.

## Learning Outcomes

- Understand multi-agent AI architecture.
- Learn supervisor-based agent coordination.
- Create specialised AI agents using LangGraph.
- Integrate tools with individual agents.
- Understand task delegation and agent communication.
- Build collaborative AI workflows.

## Future Enhancements

- Add more specialised agents.
- Integrate additional APIs and tools.
- Implement agent memory.
- Add human-in-the-loop approval.
- Introduce structured outputs and error handling.
- Build a user-friendly interface using Gradio or Streamlit.

## Note

This is an educational implementation of a supervisor-based multi-agent system. The research agent requires internet connectivity, and the mathematics agent uses custom Python functions.

## Author

Developed as part of hands-on learning in **Generative AI and Agentic AI**.
