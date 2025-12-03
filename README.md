# Chatbot in LangGraph

This repository contains multiple examples of chatbots built using **[LangGraph](https://github.com/langchain-ai/langgraph)** with **Streamlit** frontends.
It demonstrates how to build production-style conversational agents with:

* Basic conversational flows
* Streaming responses
* Tool-calling agents
* RAG (Retrieval-Augmented Generation)
* Database-backed memory
* MCP (Model Context Protocol) integrations

---

## ✨ Features

* **LangGraph-based agents** with clear graph definitions for control flow.
* **Streamlit UI** for chatting with the agents in the browser.
* Examples for:

    * Standard chatbot
    * Streaming responses
    * Threaded conversations
    * Tool-based agents
    * RAG-powered chatbot
    * Database-backed chatbot
    * MCP-integrated chatbot

---

## 🗂 Project Structure

> Filenames are grouped by backend (LangGraph graph) and frontend (Streamlit UI).

* `langgraph_backend.py`
  Basic LangGraph chatbot backend.

* `langgraph_tool_backend.py`
  LangGraph agent that can call tools (e.g., calculators, utilities, etc.).

* `langgraph_rag_backend.py`
  RAG-enabled LangGraph backend (retrieval + generation).

* `langgraph_database_backend.py`
  Backend that uses a database for storing / retrieving conversation or knowledge.

* `langgraph_mcp_backend.py`
  Backend for MCP-based tools / integrations.

* `streamlit_frontend.py`
  Simple Streamlit chat UI for the basic chatbot.

* `streamlit_frontend_streaming.py`
  Streamlit UI with **streaming responses**.

* `streamlit_frontend_threading.py`
  Streamlit UI demonstrating threaded / multi-session conversations.

* `streamlit_frontend_tool.py`
  UI for the tool-calling agent.

* `streamlit_rag_frontend.py`
  UI for the RAG chatbot.

* `streamlit_frontend_database.py`
  UI for the database-backed chatbot.

* `streamlit_frontend_mcp.py`
  UI for the MCP-based chatbot.

* `requirements.txt`
  Python dependencies for all examples.

---

## ✅ Prerequisites

* **Python** 3.10+ (recommended)
* An **OpenAI-compatible API key** (e.g., `OPENAI_API_KEY`) or other LLM provider key as configured in the code
* (Optional) Access to:

    * A vector database (e.g., in-memory, FAISS, or other) for the RAG example
    * A database (e.g., SQLite, Postgres) for the DB example
    * MCP-compatible tools for the MCP example

---

## 🚀 Setup & Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/campusx-official/chatbot-in-langgraph.git
   cd chatbot-in-langgraph
   ```

2. **Create & activate a virtual environment** (recommended)

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set environment variables**

   At minimum, set your LLM key (adjust name to match the code if needed):

   ```bash
   export OPENAI_API_KEY=your_api_key_here      # macOS / Linux
   # set OPENAI_API_KEY=your_api_key_here      # Windows PowerShell / CMD
   ```

   Some examples (RAG / DB / MCP) may require extra configuration (e.g., DB connection strings, tool endpoints).
   Update those values in the corresponding backend files or `.env` (if used).

---

## 💬 Running the Chatbots

Each example is a combination of a `langgraph_*_backend.py` and a `streamlit_*_frontend.py`.
To run a specific example, use `streamlit run` with the desired frontend.

### 1. Basic Chatbot

```bash
streamlit run streamlit_frontend.py
```

Open the URL shown in the terminal (usually `http://localhost:8501`) and start chatting.

---

### 2. Streaming Chatbot

```bash
streamlit run streamlit_frontend_streaming.py
```

This variant streams tokens as they are generated for a smoother UX.

---

### 3. Threaded / Multi-Conversation Chatbot

```bash
streamlit run streamlit_frontend_threading.py
```

This example demonstrates handling multiple threads / sessions of conversation.

---

### 4. Tool-Calling Agent

```bash
streamlit run streamlit_frontend_tool.py
```

Showcases an agent that can call tools (e.g., utilities exposed in `langgraph_tool_backend.py`) via LangGraph.

---

### 5. RAG (Retrieval-Augmented Generation) Chatbot

```bash
streamlit run streamlit_rag_frontend.py
```

This example uses `langgraph_rag_backend.py` to:

* Retrieve relevant context from a store (e.g., documents / knowledge base)
* Pass it to the LLM for grounded responses

You may need to configure:

* Where documents are loaded from
* Which embeddings model and vector store are used

---

### 6. Database-Backed Chatbot

```bash
streamlit run streamlit_frontend_database.py
```

Demonstrates connecting LangGraph agents to a database (for example, storing history or fetching domain data).
Check `langgraph_database_backend.py` for connection details and adjust as per your environment.

---

### 7. MCP-Integrated Chatbot

```bash
streamlit run streamlit_frontend_mcp.py
```

Uses `langgraph_mcp_backend.py` to connect the chatbot to MCP-compatible tools / services.
You’ll need to configure MCP-specific settings (endpoints, tokens, tools) in that backend.

---

## 🧱 How It Works (High-Level)

1. **Graph Definition (Backend)**
   Each `langgraph_*_backend.py` file defines:

    * Nodes (LLM calls, tools, retrievers, DB queries)
    * Edges / transitions (how control flows between nodes)
    * State (messages, context, retrieved docs, etc.)

2. **UI Layer (Streamlit Frontend)**
   The `streamlit_*` files:

    * Render a chat interface (input box + chat history)
    * Send user messages to the LangGraph backend
    * Display responses (optionally with streaming)

3. **LLM & Tools**
   The backend wires:

    * LLM calls (e.g., OpenAI, other providers)
    * Tools / retrievers / databases
    * Any additional logic for routes, retries, etc.





