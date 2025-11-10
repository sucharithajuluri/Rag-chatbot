# 🤖 RAG Chatbot — FastAPI + ChromaDB + Claude API

A **Retrieval-Augmented Generation (RAG)** chatbot built with **FastAPI** (backend) and **React + Vite** (frontend).  
It allows users to upload documents, extracts and chunks their text, stores them in a **vector database (ChromaDB)**, and uses **Claude API** for intelligent, context-aware answers.

---

## 🧠 Features

✅ Upload and process PDF, TXT, or JSON documents  
✅ Automatic text extraction and cleaning  
✅ Chunking with token/sentence/paragraph strategies  
✅ Vector embeddings stored using **ChromaDB**  
✅ Context-aware chat responses powered by **Claude API**  
✅ Caching and session management using **Redis**  
✅ Clean UI built with **React + Tailwind CSS**

---

## 🏗️ Project Structure

Rag-chatbot/
│
├── backend/ # FastAPI backend
│ ├── main.py # Main API entry point
│ ├── run.py # Script to start FastAPI server
│ ├── redis_service.py # Handles Redis session management
│ ├── models.py # Data models and schemas
│ ├── llm_service.py # Claude API integration and RAG logic
│ ├── document_processor.py # Text extraction, cleaning, and chunking
│ ├── chroma_db/ # ChromaDB vector database files
│ ├── uploads/ # Uploaded documents
│ ├── requirements.txt # Backend dependencies
│ ├── .env.example # Example environment variables (safe for GitHub)
│ └── venv/ # Virtual environment (not uploaded)
│
├── frontend/ # React frontend (Vite + Tailwind)
│ ├── src/ # React components and pages
│ ├── package.json # Frontend dependencies
│ ├── vite.config.js # Vite configuration
│ └── tailwind.config.js # Styling setup
│
├── docs/ # Documentation and setup guides
│ └── Phase1_Setup.md
│
├── README.md # Project overview (this file)
└── .gitignore # Files/folders to ignore in Git
