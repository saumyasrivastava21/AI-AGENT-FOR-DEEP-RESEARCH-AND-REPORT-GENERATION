# 🤖 Agentic AI Report Writer

A fully autonomous multi-agent AI system that takes a topic and generates a structured, research-backed markdown report end-to-end with minimal human input.

It performs planning, real-time web research, parallel section writing, and final compilation using a stateful graph-based architecture.

---

## 🚀 Features

- 🧠 Automatic report planning from a single topic  
- 🌐 Real-time web research using external search APIs  
- ⚡ Parallel section generation using multi-agent execution  
- 📝 Fully structured markdown report output  
- 📚 Cited and context-aware responses  
- 🔁 Stateful orchestration across agents  
- 🧩 Fault-tolerant execution with safe fallbacks  

---

## 🏗️ System Architecture

### 1️⃣ Planning Phase
- Input: Topic  
- Output: Structured report plan (sections + queries)

The planner:
- Breaks topic into logical sections  
- Generates targeted search queries per section  
- Defines report structure (Intro → Core → Conclusion)

---

### 2️⃣ Research + Writing Phase (Parallel Execution)

Each section runs as an independent sub-agent:

- Generates optimized search queries  
- Fetches real-time web data  
- Writes structured markdown content  
- Adds citations from retrieved sources  

⚡ All section agents run in parallel for maximum throughput.

---

### 3️⃣ Compilation Phase

- Aggregates all generated sections  
- Writes Introduction and Conclusion  
- Ensures logical flow and formatting  
- Produces final markdown report  

---

## 🧠 Key Design Decisions

- Stateful orchestration using graph-based execution  
- Parallel-first design for section generation  
- Strict schema validation for safe agent communication  
- Controlled context window management  
- Modular separation of planning, research, and writing  

---

## 🧩 Tech Stack

- LangGraph — multi-agent workflow orchestration  
- LangChain — prompt chaining & structured outputs  
- Groq (LLaMA 3.3 70B) — fast LLM inference  
- Tavily Search API — real-time web retrieval  
- Pydantic — schema validation  
- Async Python — concurrent execution engine  

---

## ⚙️ Execution Flow

Input Topic  
→ Report Planner Agent  
→ Section-wise Query Generation  
→ Parallel Section Agents  
→ Web Research + Writing  
→ Report Compiler  
→ Final Markdown Report  

---

## 🔥 Core Insight

Agentic AI systems are not LLM problems — they are systems engineering problems.

LLM = reasoning engine  
Orchestration = real intelligence layer  

---

## 🧠 Challenges Solved

- Parallel state management without overwrites  
- Graph node routing debugging  
- Context overflow handling in LLM calls  
- Schema validation across agents  
- Silent runtime failures in orchestration layer  

---

## 📊 Why This Matters

Most AI agents fail in production due to:

- No state management  
- No parallel execution strategy  
- No error recovery system  
- No orchestration layer  

This system fixes all of them using graph-based design.

---

## ⚡ Outcome

- Fully autonomous report generation system  
- Scalable multi-agent execution  
- Production-grade AI architecture  

---

## 📌 Example

Input: "Impact of AI on healthcare"

Output: Structured, cited, multi-section research report generated automatically.

---

## 📜 License

MIT License
