# Karthikeya Suppa

**Software Developer @ Cognizant (CTS) · 1.5 YOE · Progressing toward Forward Deployed Engineer (FDE)** · Bengaluru, India

I build full-stack software systems, observability pipelines, and applied AI applications—taking ambiguous, real-world problems from architecture and data modeling through to usable, end-to-end products.

[![Portfolio](https://img.shields.io/badge/Portfolio-karthikeyasuppa.github.io-0f172a?style=flat-square&logo=githubpages&logoColor=white)](https://karthikeyasuppa.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Karthikeya%20Suppa-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthikeyasuppa/)
[![GitHub](https://img.shields.io/badge/GitHub-KarthikeyaSuppa-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/KarthikeyaSuppa)
[![Email](https://img.shields.io/badge/Email-karthikeyasuppa01%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:karthikeyasuppa01@gmail.com)

---

## Experience & FDE Direction

- **Software Developer — Cognizant Technology Solutions (CTS)** *(Jun 2025 – Present · Bengaluru, India · 1.5 YOE)*:
  - **Observability & Dashboard Migration:** Contributed to migrating and rebuilding **150+ dashboards, alerts, and reports** from **Splunk** to **Grafana**, translating legacy SPL query logic and configuring dashboard variables, panels, thresholds, conditional formatting, query-cost tuning, and UAT validation.
  - **Metadata Extraction & LLM Governance:** Built backend and frontend components for column-level metadata extraction across **6 formats** (`JSON`, `XML`, `XLSX`, `Parquet`, `CSV`, `HTML`), integrating schema-only LLM APIs (**Claude Sonnet 4.5**, with zero raw records sent) to generate dataset/column descriptions and label **PHI, PCI, and NPI** fields for reviewer export.
- **Path to Forward Deployed Engineer (FDE)**: Pairing enterprise delivery discipline in regulated banking and payments environments with rapid end-to-end execution across **applied & on-device AI**, **human-in-the-loop review UX**, **data governance pipelines**, and **cross-stack integration**.

---

## Featured Engineering Work

| Project | Focus | Core Stack |
|---|---|---|
| [**MilkyShell (`MilkyShell`)**](https://github.com/KarthikeyaSuppa/MilkyShell) | Windows 11 translucent desktop shell overlay and hybrid local-first AI assistant with SQLite WAL/FTS5 persistence, 3-tier execution guardrails, and WASAPI voice wake | Tauri v2, Rust (Win32/WinRT), React 19, TypeScript, SQLite, Ollama / Groq |
| [**Quillnight (`viewquill`)**](https://github.com/KarthikeyaSuppa/viewquill) *(Pinned)* | Local-first AI writing & storyboarding studio designed for dyslexic writers, featuring diff-based AI editing, encrypted `.quillproj` bundles, and cross-device Notes sync | React 19, TypeScript, FastAPI, SQLAlchemy/Alembic (29 tables), FTS5/`sqlite-vec`, LiteLLM SSE, AES-256-GCM |
| [**Fini (`fini`)**](https://github.com/KarthikeyaSuppa/fini) *(Pinned)* | Privacy-first personal finance Android app for India with on-device GGUF LLM inference, automated bank/UPI SMS parsing, and local agentic tools | Kotlin, Jetpack Compose, Hilt, Room + SQLCipher, C++17 JNI (`llama.cpp`), Glance |
| [**Gringotts (`Gringotts`)**](https://github.com/KarthikeyaSuppa/Gringotts) *(Pinned)* | Full-stack digital banking web app supporting JWT auth, multi-account (`SAVINGS`/`CREDIT`) and card lifecycles, transactional fund transfers, beneficiary limits, and CSV exports *(28 REST checks verified)* | Java 21, Spring Boot 4.0.0, Spring Security, HS256 JWT, JPA/MySQL, React 19, Vite |
| [**LWMS (`lwms`)**](https://github.com/KarthikeyaSuppa/lwms) *(Pinned)* | Enterprise Logistics Warehouse Management System (`SwiftStore`) covering inventory, locations, equipment maintenance, shipments, and operational analytics | Java 21, Spring Boot 3.5.5, Spring Security (6-role RBAC), JPA/MySQL, Thymeleaf |
| [**VIBE (`VIBE`)**](https://github.com/KarthikeyaSuppa/VIBE) *(Pinned)* | Interactive RAG story builder combining ColBERT-XM semantic retrieval, character relationship graphs, LLM generation, and feedback weighting *(CRC Press book chapter foundation)* | Python, FastAPI, React 18, ColBERT-XM, Pinecone, MongoDB, NetworkX, Groq |
| [**Math_agent**](https://github.com/KarthikeyaSuppa/Math_agent) | Hybrid RAG assistant that routes math queries between a local Pinecone PDF knowledge base and domain-restricted Tavily web search with guardrails | Python, Streamlit, Pinecone, HuggingFace (`all-MiniLM-L6-v2`), Tavily, Groq |
| [**ATLAS**](https://github.com/KarthikeyaSuppa/ATLAS) | Applied LLM resume screening and candidate evaluation workspace with weighted scoring and downloadable HTML reports | Python, Streamlit, Groq (`llama-3.3-70b-versatile`), PyPDF2, FastText |

---

## Publication, Honors & Writing

- **Published Book Chapter (First Author, 2025):** [*Dynamic narrative generation: Integrating retrieval-augmented generation with large language models for enhanced storytelling systems*](https://www.taylorfrancis.com/chapters/edit/10.1201/9781003675242-31/dynamic-narrative-generation-integrating-retrieval-augmented-generation-large-language-models-enhanced-storytelling-systems-suppa-karthikeya-byathala-teja-gudiboina-karthik-bharath-nandan-vadla-haindavi-ponguvala-gebreyes-gebeyehu-geleta) — *Multi-Disciplinary Research and Sustainable Development* (1st ed.), **CRC Press (Taylor & Francis)**, 2025 (presented March 2025).
- **Honors & Awards:** **Google Gen AI Academy** (Hack2Skill x Google, 2025 — **#1 in June** and **#10 in July** among ~1.5 lakh participants); **Microsoft Asia AI Odyssey Challenge** (2024).
- **Medium Series (Apr–May 2025):** 5 technical articles accompanying `VIBE` on MongoDB narrative design, ColBERT vs. BERT semantic search, RAG storytelling, and prompt engineering.
- **Education:** B.Tech in Computer Science & Engineering (Data Science), KG Reddy College of Engineering and Technology (JNTUH), 2021–2025 (`CGPA 7.92`).

---

## Technical Stack

- **Languages:** Java, Python, Kotlin, TypeScript / JavaScript, SQL / PL/SQL, C++ (JNI)
- **Backend & Persistence:** Spring Boot, Spring Security, JPA/Hibernate, FastAPI, SQLAlchemy, Alembic, MySQL, SQLite (FTS5 / `sqlite-vec` / SQLCipher), Room, MongoDB
- **Observability, Frontend & Mobile:** Splunk (SPL), Grafana, React 18/19, Vite, Tailwind CSS, React Flow, Jetpack Compose, Material 3, Thymeleaf
- **Applied AI & Retrieval:** On-device `llama.cpp` (GGUF), Ollama, Claude API, LiteLLM, Groq, Pinecone, ColBERT-XM, HuggingFace Sentence-Transformers, NetworkX, scikit-learn, Pandas

---

## Explore More

- **Static Portfolio Site:** [karthikeyasuppa.github.io](https://karthikeyasuppa.github.io)
- **Additional Repositories:** [AICTE-Internship](https://github.com/KarthikeyaSuppa/AICTE-Internship) *(NLP Resume Screening)* · [My-Mini-Project](https://github.com/KarthikeyaSuppa/My-Mini-Project) *(Pizza Sales Forecasting, R² = 0.884)* · [Quantium-Proj](https://github.com/KarthikeyaSuppa/Quantium-Proj) *(Forage Job Simulation)* · [British-Airways-proj](https://github.com/KarthikeyaSuppa/British-Airways-proj) *(Forage Job Simulation)* · [CommonWealth-Bank-proj](https://github.com/KarthikeyaSuppa/CommonWealth-Bank-proj) *(Forage Job Simulation)* · [insternship01](https://github.com/KarthikeyaSuppa/insternship01) *(AppSec Labs)*
