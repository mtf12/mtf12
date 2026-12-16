<h1 align="center">Hi, I'm Mohamed Talaat Fayez 👋</h1>

<p align="center">
  <a href="https://github.com/mtf12">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1200&color=2F81F7&center=true&vCenter=true&width=720&lines=AI+Engineer;Generative+AI+%C2%B7+LLMs+%C2%B7+RAG+%C2%B7+AI+Agents;Permission-aware+AI+assistants+for+business+data;Arabic+%2B+English+LLM+applications" alt="AI Engineer | Generative AI · LLMs · RAG · AI Agents" />
  </a>
</p>

<p align="center">
  AI Engineer in Dubai, UAE. I build production-oriented LLM applications:<br/>
  permission-aware AI assistants, RAG pipelines, tool-calling agents and automated LLM evaluation, in Arabic and English.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohamedtalaatfayez/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mohammedtalaatfayez@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Dubai%2C%20UAE-1F2937?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Dubai, UAE" />
</p>

---

## 🚀 Featured projects

### Uora · Permission-aware AI assistant for business systems
A bilingual Arabic-English assistant that answers business questions over live company data and internal documents.
- Code-enforced security around the LLM tools: read-only validated SQL, role- and row-level permissions from verified JWT claims.
- A two-layer guard checks every number against tool results and cites its source and data timestamp.
- Hybrid RAG (vector + keyword, reranked with BGE-reranker-v2-m3) running on local models.

**Python · FastAPI · Tool Calling · Hybrid RAG · sqlite-vec · JWT/RBAC · SSE · Docker · GitHub Actions**
<br/>[**Live demo**](https://uora-demo.vercel.app/) · Source code is private (client project)

### HireLens · AI hiring platform with LLM screening and an HR pipeline
An end-to-end hiring platform built on n8n, with a careers site and an English/Arabic HR console.
- LLM requirement checks turned into a 0–100 score by a fixed formula in code.
- CV text treated as untrusted data, with prompt-injection defense and row-level security on every table.
- A weekly automated benchmark agrees with the expected decision on 32 of 33 CVs.

**n8n · LLM APIs · Prompt Engineering · Supabase (PostgreSQL, RLS) · JavaScript · LLM Evaluation**
<br/>[**GitHub**](https://github.com/mtf12/HireLens) · [**Live demo**](https://cv-screener-frontend-eight.vercel.app/)

### miniGPT · Bilingual Arabic + English GPT from scratch
A 35.4M-parameter decoder-only GPT written and trained from scratch in PyTorch on Arabic and English Wikipedia.
- Full data pipeline: corpus cleaning, language balancing, leak-free splits and a shared 32k byte-level BPE tokenizer.
- Validation loss cut from 4.32 to 3.81 (perplexity 75 to 45) across three mixed-precision runs.

**Python · PyTorch · Transformers · BPE Tokenizer · Mixed Precision**
<br/>[**GitHub**](https://github.com/mtf12/minigpt)

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,docker,githubactions,postgres,supabase,sqlite,js,git,linux,vercel&perline=12" alt="Tech stack" />
</p>

<p align="center">
  <b>LLMs & GenAI:</b> LLM APIs (Anthropic, OpenAI-compatible, Gemini, Groq) · RAG · Hybrid Search · Embeddings · Reranking · Tool Calling · AI Agents · LLM Evaluation · Guardrails<br/>
  <b>ML & Data:</b> PyTorch · Transformers · Hugging Face · scikit-learn · XGBoost · Pandas · NumPy<br/>
  <b>Engineering:</b> FastAPI · SQL · SQLAlchemy · pytest · mypy · Docker · CI/CD · n8n
</p>
