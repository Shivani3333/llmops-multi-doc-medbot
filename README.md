
# 🧠 LLMOps Multi-Document Chat (MedBot)

A FastAPI-based application that allows users to upload documents and chat with them using a **Retrieval-Augmented Generation (RAG)** pipeline.

---

## 🚀 Features

- 📄 Upload documents (TXT, PDF, etc.)
- 🔍 Automatic text chunking & embedding
- 🧠 Semantic search using vector database (FAISS)
- 💬 Chat with your documents
- ⚡ FastAPI backend with REST APIs
- 🌐 Simple frontend (HTML + CSS)

---

## 🏗️ Project Structure

```

llmops/
│
├── multi_doc_chat/        # Core logic (RAG pipeline)
├── faiss_index/           # Vector database (ignored in production)
├── logs/                  # Application logs
├── static/                # CSS files
├── templates/             # HTML frontend
│
├── main.py                # FastAPI app entry point
├── test.py                # Testing script
├── requirements.txt       # Dependencies
├── pyproject.toml         # Project config
├── uv.lock                # Dependency lock file
├── .gitignore             # Ignored files
└── README.md              # Documentation

```

---

## ⚙️ Tech Stack

- **Backend:** FastAPI
- **LLM Framework:** LangChain
- **Embeddings:** Sentence Transformers
- **Vector DB:** FAISS
- **Frontend:** HTML, CSS
- **Server:** Uvicorn

---

## 🔄 How It Works

```

Upload Document → Chunk Text → Generate Embeddings →Evaluate in langsmith-> Store in FAISS → Query → Retrieve Relevant Chunks → Generate Answer

````

---

## 🛠️ Setup Instructions

### 1️⃣ Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/llmops-multi-doc-medbot.git
cd llmops-multi-doc-medbot
````

---

### 2️⃣ Create virtual environment

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
```

---

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Set environment variables

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

---

### 5️⃣ Run the application

```bash
uvicorn main:app --reload
```

---

## 🌐 API Endpoints

### 📤 Upload Documents

```http
POST /upload
```

* Upload files to create a session
* Returns `session_id`

---

### 💬 Chat with Documents

```http
POST /chat
```

```json
{
  "session_id": "your_session_id",
  "message": "Your question"
}
```

---

## 📌 Important Notes

* ❌ Dataset files are not included due to size limits But can be downloaded from https://www.kaggle.com/datasets/dhivyeshrk/diseases-and-symptoms-dataset/data and for txt format https://www.kaggle.com/code/shivani9630/medbot-data using this.
* ❌ FAISS index files are not pushed to GitHub
* 🔐 API keys are managed using environment variables

---

## 🧪 Example Workflow

1. Upload a document related to medical questions answers via `/upload`
2. Get `session_id`
3. Use `/chat` to ask questions

---

## 🔒 Security

* API keys are stored using `.env`
* Sensitive data is excluded via `.gitignore`

---

## 🚀 Future Improvements

* Add authentication
* Persistent vector database (ChromaDB / Pinecone)
* UI enhancements
* Deployment (Docker, AWS, Render)

---

## 👩‍💻 Author

**Shivani**

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!

```

