# 📘 AI Learning Coach – RAG Chatbot

An AI-powered **Retrieval-Augmented Generation (RAG)** chatbot that enables users to upload multiple PDF documents and interact with them using natural language. The application retrieves relevant information from uploaded documents through semantic search before generating context-aware responses using an LLM.

---

## 🚀 Features

- 📄 Upload multiple PDF documents
- 💬 Chat with your PDFs using natural language
- 🔍 Semantic search using vector embeddings
- 🧠 Google Gemini Embeddings for document representation
- 🤖 Groq GPT-OSS-20B as the Large Language Model
- 📚 LangChain Retriever Tool
- ⚡ LangGraph Agent with conversation memory
- 💾 In-Memory Vector Store
- 🎨 Clean and responsive Streamlit interface
- 🔒 Answers generated only from uploaded documents

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend Development |
| Streamlit | Web Application |
| LangChain | RAG Pipeline |
| LangGraph | AI Agent & Memory |
| Google Gemini Embeddings | Text Embeddings |
| Groq GPT-OSS-20B | Large Language Model |
| PyPDFLoader | PDF Processing |
| RecursiveCharacterTextSplitter | Text Chunking |
| InMemoryVectorStore | Vector Database |
| python-dotenv | Environment Variable Management |

---

## 📂 Project Structure

```text
AI_Learning_Coach/
│
├── AI_Coach.py
├── requirements.txt
├── .env
├── README.md
├── assets/
├── utils/
└── sample_pdfs/
```

---

## ⚙️ How It Works

1. User uploads one or more PDF documents.
2. PDFs are loaded using **PyPDFLoader**.
3. Documents are split into smaller chunks.
4. Google Gemini generates embeddings for each chunk.
5. Chunks are stored inside an In-Memory Vector Store.
6. User asks a question.
7. Semantic search retrieves the most relevant chunks.
8. LangGraph Agent uses the retrieved context.
9. Groq GPT-OSS-20B generates the final answer.
10. Response is displayed in the Streamlit interface.

---

## 🧩 System Architecture

```text
                 User
                   │
                   ▼
            Streamlit UI
                   │
                   ▼
           Upload PDF Files
                   │
                   ▼
            PyPDFLoader
                   │
                   ▼
          Text Chunking
                   │
                   ▼
      Google Gemini Embeddings
                   │
                   ▼
       InMemory Vector Store
                   │
                   ▼
        Semantic Retriever
                   │
                   ▼
          LangGraph Agent
                   │
                   ▼
         Groq GPT-OSS-20B
                   │
                   ▼
            Final Response
```

---

## 📦 Installation

### 1. Clone Repository

```bash
git clone https://github.com/your-username/AI-Learning-Coach.git
cd AI-Learning-Coach
```

### 2. Create Virtual Environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
GOOGLE_API_KEY=YOUR_GOOGLE_API_KEY
GROQ_API_KEY=YOUR_GROQ_API_KEY
```

---

## ▶️ Run the Application

```bash
streamlit run AI_Coach.py
```

The application will launch in your browser.

---

## 💬 Example Questions

- Summarize this document.
- What are the main objectives?
- Explain Chapter 2.
- List the important concepts.
- Compare two sections.
- Give me key takeaways.

---

## 📸 Screenshots

> Add screenshots of your application here.

```
assets/
├── home.png
├── upload.png
└── chat.png
```

---

## 🔮 Future Enhancements

- ✅ ChromaDB / FAISS support
- ✅ Source citations
- ✅ DOCX, PPTX & Excel support
- ✅ Chat history export
- ✅ Voice interaction
- ✅ User authentication
- ✅ Persistent vector database
- ✅ Cloud deployment

---

## 🎯 Learning Outcomes

This project demonstrates:

- Retrieval-Augmented Generation (RAG)
- PDF document processing
- Text chunking strategies
- Embedding generation
- Semantic search
- Vector databases
- LangChain tools
- LangGraph agents
- Streamlit application development
- Conversational AI

---

## 📄 License

This project is intended for educational and learning purposes.

---

## 👨‍💻 Author

**Tirth Patel**

---
