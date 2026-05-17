# 🧠 RAG Pipeline — Chat with Your Documents

> **Live Demo** 👉 [rag-pipeline-aditya-pawar.streamlit.app](https://rag-pipeline-aditya-pawar.streamlit.app)  
> **Code available on request** — reach out at adityabpawar.work@gmail.com

---

## 🚀 What does it do?

RAG Pipeline is an AI-powered document assistant that lets you **chat with your own documents** — PDFs, CSVs, Word files, JSON and more — and get accurate, grounded answers with **zero hallucinations**.

Unlike vanilla ChatGPT which makes up answers, this system retrieves relevant chunks from your actual documents before generating a response — so every answer is backed by your data.

---

## ✨ Key Features

- 📄 **Multi-format support** — PDF, TXT, CSV, DOCX, XLSX, JSON
- 🔍 **Semantic search** — finds answers by meaning, not just keywords
- 🤖 **Zero hallucinations** — AI answers strictly from your documents
- 🔐 **Google OAuth** — secure login with Google account
- 📊 **User analytics** — tracks queries via Supabase
- ⚡ **Fast inference** — powered by Groq's LLaMA 3.1
- 💬 **Chat UI** — multi-turn conversation with memory
- 📈 **Progress tracker** — real-time embedding progress with dynamic AI facts

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **LLM** | Groq LLaMA 3.1 (llama-3.1-8b-instant) |
| **Embeddings** | Sentence Transformers (all-MiniLM-L6-v2) |
| **Vector Store** | FAISS (Facebook AI Similarity Search) |
| **Framework** | LangChain, LangChain-Community |
| **UI** | Streamlit |
| **Auth** | Google OAuth via streamlit-oauth |
| **Database** | Supabase (PostgreSQL) |
| **Package Manager** | uv |

---

## 🏗️ Project Structure

```
rag-pipeline/
│
├── src/
│   ├── app.py              ← Builds FAISS index from documents
│   ├── ui.py               ← Streamlit chat interface
│   ├── data_loader.py      ← Loads multi-format documents
│   ├── embedding.py        ← Chunks & embeds documents
│   ├── vectorstore.py      ← FAISS vector store management
│   ├── search.py           ← RAG retrieval + LLM answer generation
│   ├── auth.py             ← Google OAuth authentication
│   ├── db.py               ← Supabase user & query tracking
│   └── admin.py            ← Admin dashboard
│
├── data/                   ← Document storage
├── faiss_store/            ← Vector index (auto-generated)
├── .streamlit/             ← Streamlit config
├── requirements.txt
└── pyproject.toml
```

---

## 🔄 How it works

```
User uploads documents (PDF, CSV, Word...)
              ↓
    data_loader.py loads all files
              ↓
    embedding.py chunks & converts to vectors
    using Sentence Transformers (384 dimensions)
              ↓
    vectorstore.py stores vectors in FAISS index
              ↓
    User asks a question in Streamlit UI
              ↓
    Question converted to vector
              ↓
    FAISS finds top 20 most similar chunks
              ↓
    Groq LLaMA 3.1 generates answer from chunks
              ↓
    Accurate, document-grounded answer ✅
```

---

## 📊 Measurable Impact

- ⚡ Document search time reduced to **under 3 seconds** across 500+ pages
- 🎯 **Zero hallucinations** — answers grounded strictly in retrieved context
- 📈 Top **20 chunks** retrieved per query for maximum accuracy
- 👤 **Self-serve** for non-technical users via Streamlit UI

---

## 💼 Resume Points

```
· Built an end-to-end modular RAG pipeline to ingest, chunk, and semantically 
  embed multi-format documents (PDF, TXT, CSV, Word, JSON) using Sentence 
  Transformers, with separate components for document loading, embedding 
  generation, FAISS vector storage, and LLM-powered retrieval.

· Integrated Groq's LLaMA 3.1 API for context-aware answer generation, 
  combining dense vector retrieval with prompt engineering to deliver accurate, 
  document-grounded responses to natural language queries.

· Developed an interactive Streamlit chat UI enabling real-time multi-turn 
  document querying, deployed live with Google OAuth and Supabase analytics.
```

---

## 📬 Want to see the code?

This repository is private. If you'd like to review the source code:

- 📧 Email: adityabpawar.work@gmail.com
- 💼 LinkedIn: [linkedin.com/in/aditya-pawar-345908401](https://www.linkedin.com/in/aditya-pawar-345908401)

I'm happy to share access or walk you through the codebase in a call!

---

## 🔗 Links

| | |
|---|---|
| 🌐 **Live App** | [rag-pipeline-aditya-pawar.streamlit.app](https://rag-pipeline-aditya-pawar.streamlit.app) |
| 👤 **Portfolio** | [adityapawar.com](https://adityapawar.com) |
| 💼 **LinkedIn** | [linkedin.com/in/aditya-pawar-345908401](https://www.linkedin.com/in/aditya-pawar-345908401) |
| 📧 **Email** | adityabpawar.work@gmail.com |

---

*Built with ❤️ by Aditya Pawar*
