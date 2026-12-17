# Conversational PDF RAG Chatbot with Groq LLM and Session-Based Memory

An interactive Streamlit application that lets users upload a PDF, ask questions about its contents, and continue the discussion with context-aware follow-up questions.

## Overview

This project demonstrates a Retrieval-Augmented Generation (RAG) workflow. It extracts text from an uploaded PDF, splits the text into overlapping chunks, creates vector embeddings, and stores them in ChromaDB. When a user asks a question, the application retrieves relevant document content and passes it to a Groq-hosted language model to generate an answer.

The application also uses LangChain message history and a user-provided session ID to maintain conversation context during the active Streamlit session.

## Features

- **PDF upload:** Upload a PDF through the Streamlit interface.
- **Text extraction:** Load PDF content with `PyPDFLoader`.
- **Chunking:** Split long documents into smaller overlapping sections using `RecursiveCharacterTextSplitter`.
- **Embeddings:** Generate vector embeddings using Ollama's `nomic-embed-text` model.
- **Vector storage and retrieval:** Store document chunks in ChromaDB and retrieve relevant content for a question.
- **RAG-based question answering:** Use retrieved document context to ground the language model's responses.
- **Context-aware follow-ups:** Reformulate follow-up questions using the conversation history before retrieval.
- **Session-based chat history:** Use `RunnableWithMessageHistory` and a custom session ID to keep separate histories in the running app.
- **Streamlit UI:** Provide a simple interface for API-key entry, PDF upload, questions, answers, and viewing chat history.

## How It Works

1. The user enters a Groq API key and a session ID.
2. The user uploads a PDF file.
3. `PyPDFLoader` extracts the document's text and page metadata.
4. `RecursiveCharacterTextSplitter` creates chunks (configured in the supplied code with a chunk size of 2,000 characters and an overlap of 200).
5. Ollama's `nomic-embed-text` embedding model converts chunks into vectors.
6. ChromaDB stores the vectors and associated document chunks.
7. The history-aware retriever uses previous messages to interpret follow-up questions and retrieve relevant chunks.
8. The Groq-hosted LLM generates an answer using the retrieved context and conversation history.
9. `RunnableWithMessageHistory` stores the messages against the supplied session ID in the application's in-memory session store.

## Architecture

```text
PDF Upload
    |
    v
PyPDFLoader (text extraction)
    |
    v
RecursiveCharacterTextSplitter
    |
    v
Ollama Embeddings (nomic-embed-text)
    |
    v
ChromaDB (vector store)
    |
User Question + Chat History
    |
    v
History-Aware Retriever
    |
    v
Relevant Document Chunks
    |
    v
Groq LLM via LangChain
    |
    v
Contextual Answer + Session Chat History
```

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| User interface | Streamlit |
| LLM provider | Groq API |
| LLM integration | LangChain `ChatGroq` |
| PDF loader | `PyPDFLoader` |
| Text splitting | `RecursiveCharacterTextSplitter` |
| Embedding model | Ollama `nomic-embed-text` |
| Vector database | ChromaDB |
| RAG and history | LangChain retrieval chains, `ChatMessageHistory`, `RunnableWithMessageHistory` |
| Environment variables | `python-dotenv` |

> **Model note:** The supplied code sets `model='openai/gpt-oss-20b'` in `ChatGroq`. It does not currently select Llama 3.1. Keep the README and resume model name aligned with the model identifier that you actually configure and successfully run through Groq.

## Project Structure

```text
Conversational-PDF-RAG/
├── app.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
└── chroma_db/              # Generated locally; do not commit user document data
```

## Prerequisites

- Python installed
- Git installed
- A Groq API key
- Ollama installed and running locally
- The `nomic-embed-text` embedding model downloaded in Ollama

Download the embedding model:

```bash
ollama pull nomic-embed-text
```

Keep the Ollama service running while using the application.

## Installation and Setup

### 1. Clone the repository

Replace `YOUR-USERNAME` with your GitHub username:

```bash
git clone https://github.com/YOUR-USERNAME/Conversational-PDF-RAG.git
cd Conversational-PDF-RAG
```

### 2. Create and activate a virtual environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Use a `requirements.txt` that matches the imports and package versions tested in your working application. LangChain package names and import paths can vary between versions.

### 4. Configure the Groq API key

The supplied application asks for the API key through a password-type Streamlit input. If you change the application to load the key from `.env`, create a local `.env` file using `.env.example` as a template.

Example `.env.example`:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
```

Never commit your real `.env` file, API key, or private PDFs to GitHub.

### 5. Run the application

```bash
streamlit run app.py
```

Open the local URL shown in the terminal by Streamlit.

## How to Use

1. Start the application.
2. Enter your Groq API key in the app.
3. Enter a session ID.
4. Upload a PDF document.
5. Ask a question about the uploaded document.
6. Read the generated answer.
7. Ask a follow-up question that refers to the previous discussion.
8. Expand the chat-history section to inspect the messages for the current session.

## Example Questions

After uploading a suitable PDF, try questions such as:

- What is the main topic of this document?
- Summarize the key points in the document.
- Explain the second point in more detail.
- What does the document say about [a topic mentioned in it]?

The answers depend on the content of the PDF provided by the user.

## Configuration and Implementation Notes

- The current code uses a default session ID of `default-session`; users should provide distinct IDs when they need separate in-memory conversation histories.
- The current history store is held in `st.session_state.store`. It is not a durable database, so chat history should not be described as permanently saved across server restarts.
- The code creates a Chroma vector store when a PDF is uploaded. For a more robust application, avoid re-embedding the same PDF on every Streamlit rerun and isolate each user's document collection.
- The code uses a local Ollama embedding model, so Ollama must be installed and running even though Groq handles LLM inference.
- The exact LangChain imports in the code should be checked against the versions pinned in `requirements.txt` before publishing.

## Limitations and Future Improvements

- Persist chat history in SQLite, PostgreSQL, or Redis so conversations can be restored after an app restart.
- Avoid repeatedly processing and embedding the same document on Streamlit reruns.
- Support multiple PDFs and separate vector collections by user/document.
- Display source filenames and page numbers alongside answers.
- Add input validation, PDF size limits, and clearer error handling.
- Add user authentication and access controls; a session ID alone is not authentication.
- Add automated tests for document loading, retrieval, and conversation flows.
- Deploy the app and include a working demo link and screenshots.

## Security

- Do not upload API keys, `.env` files, private PDFs, or generated vector database contents.
- Add sensitive files and local runtime folders to `.gitignore`.
- Do not use a session ID as a substitute for user authentication or authorization.

## Author

**Your Name**  
GitHub: `https://github.com/YOUR-USERNAME`  
LinkedIn: `YOUR-LINKEDIN-URL`

---

If you find this project useful, feel free to star the repository.
