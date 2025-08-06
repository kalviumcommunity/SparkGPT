# 🚀 SparkGPT - GenAI-Powered PySpark Assistant (Terminal-based)

**SparkGPT** is a command-line AI assistant that helps users interact with large-scale datasets using plain English. Powered by OpenAI’s GPT and PySpark, this project allows users to ask questions like “Show average sales by region” — and the assistant generates and executes the correct PySpark code behind the scenes, displaying results directly in the terminal.

---

## 📌 Overall Project Workflow

1. Load a dataset using **PySpark**.
2. Ask a natural language question (via terminal).
3. GPT generates a valid PySpark code snippet.
4. Code is executed, and results are shown in the terminal.
5. Optionally, documentation or schema information is retrieved to ground responses (RAG).

---

## 🔧 Core GenAI Concepts Used

Below are the key GenAI concepts used in this project, each explained in the context of **SparkGPT**:

---

### 1. 🧠 Prompting

> **Definition:** Crafting input messages that guide the behavior of the AI model.

**Implementation in SparkGPT:**
- We define a clear **system prompt** like:  
  _"You are a helpful data assistant that converts natural language questions into valid PySpark code using a DataFrame named 'df'. Do not explain, just return runnable code."_
- This ensures GPT knows exactly what its role is.
- The **user prompt** is dynamic: the question you type in the terminal (e.g., "Get top 5 products by sales").

---

### 2. 📦 Structured Output

> **Definition:** Returning AI responses in a machine-readable format such as JSON, code blocks, or specific patterns.

**Implementation in SparkGPT:**
- GPT is instructed to always return code inside triple backticks:
python
Copy
Edit
