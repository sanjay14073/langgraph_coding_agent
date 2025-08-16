# 🧑‍💻 Coding Agent with LangGraph & Groq

This project implements an **agentic workflow for code generation and reflection** using [LangGraph](https://python.langchain.com/docs/langgraph/), [LangChain](https://www.langchain.com/), and [Groq](https://groq.com/).  
It leverages a **state graph** to plan, generate, and iteratively refine code solutions.

---

## 🚀 Features
- 📦 **Dependency setup** with `langgraph`, `langchain-core`, `langchain-groq`, `langchain-community`, `tavily-python`, `dotenv`, `langgraph-checkpoint-sqlite`.
- 🤖 **Groq Chat Model integration** (`deepseek-r1-distill-llama-70b`) for fast code generation.
- 🔗 **LangGraph state machine** with nodes for:
  - **Planner**: defines a coding plan for the given task.
  - **Generator**: produces initial code using LLM.
  - **Reflector**: analyzes and reflects on generated code to identify edge cases.
- 📝 `generation_node`: generates initial code from `task` + `plan`.
- 🔍 `reflection_node`: reflects on the generated code and suggests improvements.
- 📊 **Graph workflow**:
  - `planner → generate`
  - `generate → reflect` or `END` (conditional)
  - `reflect → generate` (feedback loop)

---

## 📂 Project Structure
- `coding_agent.ipynb` → Main Jupyter Notebook with all code.
- **Nodes**:
  - `generation_node`: Generates code.
  - `reflection_node`: Reviews and refines code.
- **Graph setup**:
  - Edges define iterative flow between planning, generation, and reflection.

---

## ⚙️ Installation
Run the following inside the notebook or your environment:

```bash
pip install -U langgraph langchain-core langchain-groq langchain-community tavily-python python-dotenv langgraph-checkpoint-sqlite
