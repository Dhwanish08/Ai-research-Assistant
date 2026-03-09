# AI Research Assistant 📚🤖

An AI-powered research assistant that allows users to upload research papers or PDFs and interact with them through a conversational interface. The system uses **Retrieval-Augmented Generation (RAG)** to provide accurate answers grounded in the uploaded documents with proper citations.

---

## 🚀 Overview

Researchers and students often spend hours reading long research papers to extract key information. This project simplifies that process by allowing users to:

* Upload research papers (PDF format)
* Ask questions about the content
* Receive AI-generated answers grounded in the document
* View references and citations from the original paper
* Generate summaries of the document

The assistant ensures responses are **context-aware and fact-based** by retrieving relevant document sections before generating answers.

---

## ✨ Features

* 📄 **PDF Upload** – Upload research papers or any PDF document
* 🔍 **Semantic Search** – Retrieve relevant document sections using embeddings
* 💬 **Conversational Interface** – Ask questions naturally about the document
* 📚 **Citation-based Answers** – AI responses include references to document sections
* 🧠 **Document Summarization** – Generate summaries of uploaded papers
* ⚡ **Fast Retrieval** – Vector database enables efficient document search

---

## 🏗 System Architecture

User
⬇
Frontend (React + Tailwind)
⬇
Backend API (FastAPI)
⬇
Document Processing Pipeline
⬇
Text Chunking & Embeddings
⬇
Vector Database (ChromaDB / Pinecone)
⬇
Large Language Model (Gemini / OpenAI)
⬇
AI Response with Document Citations

---

## 🧰 Tech Stack

### Frontend

* React
* Tailwind CSS
* Axios

### Backend

* Python
* FastAPI
* LangChain

### AI & NLP

* Gemini API / OpenAI API
* SentenceTransformers
* Retrieval-Augmented Generation (RAG)

### Data Storage

* ChromaDB (Vector Database)

### Deployment

* Vercel (Frontend)
* Render / Railway (Backend)

---

## 📂 Project Structure

```
AI-Research-Assistant
│
├── frontend/                # React frontend
│   ├── components
│   ├── pages
│   └── services
│
├── backend/                 # FastAPI backend
│   ├── api
│   ├── services
│   ├── rag_pipeline
│   └── utils
│
├── data/                    # Uploaded documents
├── embeddings/              # Generated embeddings
├── docs/                    # Architecture diagrams & documentation
│
├── requirements.txt
├── README.md
└── .env
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/ai-research-assistant.git
cd ai-research-assistant
```

### 2️⃣ Backend Setup

```bash
cd backend
pip install -r requirements.txt
```

Create `.env`

```
GEMINI_API_KEY=your_api_key
```

Run backend

```bash
uvicorn main:app --reload
```

---

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## 🧠 How It Works

1. User uploads a research paper.
2. The system extracts text from the PDF.
3. Text is split into smaller chunks.
4. Each chunk is converted into **vector embeddings**.
5. Embeddings are stored in a **vector database**.
6. When a user asks a question:

   * Relevant chunks are retrieved using semantic search.
   * The retrieved context is sent to the LLM.
   * The LLM generates an answer using the document context.

This approach is known as **Retrieval-Augmented Generation (RAG)**.

---

## 🧪 Example Use Case

Upload:
`Attention Is All You Need.pdf`

User Query:

```
What problem does this paper solve?
```

AI Response:

```
The paper introduces the Transformer architecture,
which replaces recurrence and convolution with
self-attention mechanisms for sequence modeling.

Source:
Page 2, Paragraph 3
```

---

## 📊 Future Improvements

* Multi-document knowledge base
* Research paper comparison
* Highlight referenced sections in the PDF viewer
* Voice-based queries
* AI-generated study notes
* Collaborative research workspace

---

## 🎯 Learning Outcomes

This project demonstrates practical experience with:

* Retrieval-Augmented Generation (RAG)
* Vector databases
* LLM integration
* Semantic search
* Full-stack AI application development

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Dhwanish Desai
B.Tech Computer Science (AI/ML)
Adani University
