# 📚 RAG Chatbot using LlamaIndex, Ollama & HuggingFace

A Retrieval-Augmented Generation (RAG) chatbot that answers questions from PDF documents using **LlamaIndex**, **Ollama**, and **HuggingFace Embeddings**. The application retrieves the most relevant document chunks from a vector index and uses a local LLM to generate accurate, context-aware responses.

## 🚀 Features

- 📄 Load and process multiple PDF documents
- 🔍 Semantic search using HuggingFace embeddings
- 🧠 Local LLM inference with Ollama
- 📑 Retrieve relevant document chunks with LlamaIndex
- 💬 Interactive question-answering over PDFs
- 📌 Display source documents and similarity scores

## 🛠️ Tech Stack

- Python
- LlamaIndex
- Ollama
- HuggingFace Sentence Transformers
- PyMuPDF / SimpleDirectoryReader

## 📂 Project Structure

```
rag-lamaindex/
├── data/
├── .env
├── main.py
├── requirements.txt
└── README.md
```

## ▶️ How to Run

1. Clone the repository.
2. Install the dependencies.
3. Start the Ollama server.
4. Place your PDF files inside the `data/` folder.
5. Run the project:

```bash
python main.py
```

## 📌 Example Questions

- What is a Transformer?
- Explain RAG.
- Summarize the uploaded PDF.
- What technologies are used in this project?

## 📄 License

This project is for learning and educational purposes.
