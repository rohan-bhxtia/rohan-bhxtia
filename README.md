<!-- ══════════ ANIMATED TERMINAL HEADER (coded: edit the lines= part of the URL to update) ══════════ -->
<table align="center">
<tr>
<td>
 
🔴 🟡 🟢 &nbsp;&nbsp;&nbsp; <code>rohan@dev — ~/portfolio — zsh</code>
 
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=1100&pause=400&color=7EE787&background=0D1117&multiline=true&repeat=false&width=820&height=260&lines=%24+whoami;Rohan+Bhatia+%C2%B7+GenAI+%2F+LLM+Engineer;%24+cat+now.txt;%E2%86%92+building+gitarc%3A+why+does+this+line+of+code+exist%3F;%E2%86%92+just+shipped+ClauseLens%3A+AI+rental+lease+analyzer;%24+ls+shipped%2F;clauselens%2F+++gc-ledger%2F" alt="$ whoami → Rohan Bhatia · GenAI / LLM Engineer · building gitarc · shipped ClauseLens" />
 
</td>
</tr>
</table>
 
<p align="center">
  <code>🧠 GenAI / LLM Engineer</code>&nbsp;
  <code>💼 ex-AI Consultant</code>&nbsp;
  <code>🛠️ building gitarc</code>
</p>
 
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" height="4">
 
## 🧭 About Me
 
<table>
<tr>
<td width="56%" valign="top">
 
I spent years on the **business side of AI**: selling it, consulting on it, and working on contract-intelligence at **Sirion**. Now I'm on the **building side**, full-time.
 
- 🔨 **Building** LLM backends, RAG pipelines & AI agents, one project at a time
- 📈 **Growing in public**: every week ships something, every day gets logged
- 💡 **My edge:** I've seen what businesses actually need from AI, so I build for real problems, not demos
 
</td>
<td width="44%" valign="top">
 
```python
class Rohan:
    def __init__(self):
        self.past     = ["Business Dev",
                         "AI Consultant",
                         "Consultant @ Sirion"]
        self.now      = "GenAI / LLM Engineer"
        self.building = "gitarc 🧭 (agents + MCP)"
        self.latest   = "ClauseLens 🔍"
        self.shipped  = ["ClauseLens",
                         "GC-Ledger"]
        self.mode     = "learn → build → ship"
 
    def next(self):
        return "level up, every week"
```
 
</td>
</tr>
</table>
 
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" height="4">
 
## 🧩 Tech Stack
 
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/Docling-1F4E79?style=for-the-badge" alt="Docling" />
  <img src="https://img.shields.io/badge/RAG-FF6B6B?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/LLM%20Evaluation-6A11CB?style=for-the-badge" alt="LLM Evaluation" />
  <br />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/AI%20Agents-FF9F1C?style=for-the-badge" alt="AI Agents" />
</p>
 
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" height="4">
 
## 🛠️ Building Now: [gitarc](https://github.com/rohan-bhxtia/GitArc) 🧭
 
> **An AI agent that answers "why does this line of code exist?"** Point it at a file and line, and it digs through git history and GitHub PRs to explain the reason, with every claim cited to a commit or PR.
 
- ⛏️ Git history tools: blame and line history down to the commits that touched a line
- 🔌 Exposed as an **MCP server** (FastMCP), so any MCP client can use the same tools
- 🕸️ **LangGraph** map-reduce pipeline that summarizes each commit in parallel with Gemini
- 🕵️ **ReAct investigator agent** that pulls PRs and issues through gitarc's own MCP server, then writes a cited story of why the line exists
- 🧰 Python 3.12, uv, LangGraph, LangChain, FastMCP, Gemini, Typer CLI
 
**First real run** on [`httpx/_client.py:401`](https://github.com/encode/httpx/blob/master/httpx/_client.py): 4 agent steps, 13 LLM calls, 18.9s, and the answer was traced to PR #1532 and issue #1498.
 
🔜 Next up: citation verification, so every claim in the story is checked against real git and GitHub data.
 
*Work in progress, built in public one block at a time.*
 
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" height="4">
 
## 🚀 Latest Build: [ClauseLens](https://github.com/rohan-bhxtia/ClauseLens) 🔍
 
> **AI-powered rental agreement analyzer for Indian residential leases.** Upload a lease PDF to get 15 key terms, each with the exact quoted line and page number, or marked as not stated. Then ask questions and get cited answers.
 
It brings together my **contract-intelligence background (Sirion)** and **LLM engineering**.
 
- 🧾 **Every fact = answer + exact quote + page + status** (`found` / `not_stated` / `unclear`)
- 🔎 A check independent of the LLM confirms each quote exists in the PDF
- 🚩 6 risk rules in plain Python (the LLM extracts, the code judges), plus a needs-review list
- 🔀 Custom Gemini router: retry, backup model and response cache
- 🧱 FastAPI backend, React web app, 149 automated tests (140 backend, 9 web)
- ⚖️ Informational only, not legal advice
 
**Measured on 5 synthetic leases (75 hand-checked answers):**
 
| Metric | Result |
|---|:---:|
| Status accuracy | 94.7% (71/75) |
| Answer accuracy, when the lease states one | 96.3% (52/54) |
| Quotes found on the cited page | 100% (57/57) |
| Hit@3, embedding search (offline test) | 100% (55/55) |
| Hit@3, TF-IDF search (used by the app) | 83.6% |
 
*Early numbers on clean sample leases. Results on real leases may be lower.*
 
👉 **[Code, setup and demo](https://github.com/rohan-bhxtia/ClauseLens#readme)**
 
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" height="4">
 
## 📈 Growth Log
 
| # | Project | What I learned / will learn | Status |
|:---:|---|---|:---:|
| **01** | 💸 **[GC-Ledger](https://github.com/rohan-bhxtia/GC-Ledger)** | LLM extraction pipeline: expenses, commitments & events from WhatsApp chats | ![](https://geps.dev/progress/100) |
| **02** | 🔍 **[ClauseLens](https://github.com/rohan-bhxtia/ClauseLens)** | Document intelligence: PDF parsing, typed extraction, retrieval evaluation, quote verification, FastAPI | ![](https://geps.dev/progress/100) |
| **03** | 🧭 **[gitarc](https://github.com/rohan-bhxtia/GitArc)** | AI agents: LangGraph pipelines, MCP servers, tool calling, ReAct agents, cited answers from git history | ![](https://geps.dev/progress/40) |
 
🌱 **Still learning, and going deeper into AI agents.** gitarc is in progress now.
 
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" height="4">
 
## 📬 Let's Connect
 
<p align="center">
  <a href="mailto:rohanbhatia003@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" height="35" /></a>
  <a href="https://x.com/rohanbhxtia" target="_blank"><img src="https://img.shields.io/badge/Twitter%20%2F%20X-000000?style=for-the-badge&logo=x&logoColor=white" height="35" /></a>
  <a href="https://www.linkedin.com/in/rohan-375689223/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" height="35" /></a>
</p>
 
