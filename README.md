# Hi, I'm Mohammad Khizzar (AK) 👋

**AI & Software Engineer | IT Support Engineer** · Luton, UK
First-Class BSc (Hons) Computer Science with Information Technology, University of Bedfordshire

I build practical AI systems: LLM agents, retrieval-augmented memory, automation, and small neural networks trained from scratch. I also have hands-on enterprise IT support experience (Active Directory, Microsoft 365, Intune, SCCM, networking). I'm working towards a career in **AI, machine learning, deep learning and robotics**.

📫 khizarbhatti19@gmail.com · [LinkedIn](https://www.linkedin.com/in/mohammad-khizar-812720253/)

---

## 🔬 Featured projects

> Source code for these projects is kept in **private repositories** to protect the ideas (the EDITH series lives in the private repo `AKkhizar11/EDITH`). I'm happy to walk through the code live, or grant read access to a hiring team on request.

### EDITH: a personal AI assistant, MK2 → MK5 *(Python)*
EDITH is the AI assistant I've designed and kept rebuilding since university. The versions live together in one repo so the engineering progression is visible.

**EDITH PRO MK5: personal AI operating system (current, ~24k lines)**
- **From-scratch deep learning:** a decoder-only GPT-style transformer (causal multi-head self-attention, pre-norm blocks, weight-tied head) and a byte-level BPE tokenizer, written in PyTorch with no pretrained weights. It's trained locally on a self-built corpus (Project Gutenberg, Dolly-15k, SQuAD) with checkpoint/resume, NaN-corruption recovery and hardware-aware model sizing.
- **LLM orchestration:** one interface over Anthropic Claude, OpenAI and local Llama 3.1 (Ollama) with automatic fallback and JSON-output repair.
- **RAG memory:** knowledge ingestion into a Chroma vector store for grounded answers, plus persistent SQLite memory.
- **Multi-agent system:** a Manager agent plans goals into queued tasks for Research, Content, Finance, Jobs and Browser agents. A background worker handles retries/backoff, crash recovery and scheduling.
- **MCP server** exposing EDITH's tools to Claude clients, behind a human-approval safety gate for any write action.
- **Browser automation** (Playwright), **voice** (wake word, STT/TTS), a **PySide6 UI** with a 3D viewport, and an automated video content pipeline (scripting, TTS, Blender render, captions, upload).

**MK5 knowledge base ("brain"):** instruction-tuning datasets in JSONL (GUI-agent behaviour, motion graphics, technical Q&A), a scene-graph schema, and notes on RAG, evaluation, quantisation and continuous learning.

**EDITH MK3: local LLM agent** (Ollama, Llama 3.1 8B): streaming chat, long-term memory, web search, file read/write tools and system monitoring.

**EDITH PRO v1:** the first modular rebuild (core / agents / voice / ui packages, SQLite memory, background worker, PySide6 GUI).

**EDITH MK2:** the original desktop voice assistant (PyQt5 animated UI, speech recognition and TTS, web/Wikipedia/news lookups, email, system stats, webcam, alarms).

### AI Recruitment Agent *(Python, NLP)*
A prototype agent that runs structured candidate interviews, evaluates responses against configurable criteria and simulates hiring decisions.

### Asset & Inventory Management System *(University of Bedfordshire)*
A tablet-based system that replaced manual lab asset tracking: login, search/filter, overdue alerts, history and reporting.

### DriveLedger *(Web app)*
A mobile-first business tracker for self-employed delivery drivers: earnings, fuel, mileage, UK tax estimates, report generation and CSV export.

---

## 🛠️ Skills
**AI / ML:** PyTorch, transformers, tokenisation (BPE), LLM APIs (Claude, OpenAI), Ollama, RAG, ChromaDB, prompt engineering, multi-agent systems, MCP
**Software:** Python, JavaScript, SQL/SQLite, PySide6/Qt, REST APIs, Playwright, Git
**IT & Infrastructure:** Active Directory, group policy, Microsoft 365, Entra ID, Intune, SCCM, Windows 10/11, TCP/IP, DNS, DHCP, VPN, ServiceNow-style ITSM
