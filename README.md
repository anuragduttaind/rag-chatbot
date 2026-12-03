# RAG Chatbot with LangChain, FAISS and Groq

A Retrieval-Augmented Generation (RAG) notebook that loads a text document from a URL, finds the most relevant chunks with FAISS, and answers questions with Llama 3.1 on Groq.

## Overview
A plain LLM answers only from what it learned in training. A RAG pipeline first retrieves relevant text from a document and gives it to the LLM as context. In this notebook the document is the 2022 State of the Union speech (a public text file on GitHub). The text is split into chunks, embedded with a Hugging Face model, stored in a FAISS index, and passed to `llama-3.1-8b-instant` through LangChain's `RetrievalQA` chain.

## How it works
```mermaid
flowchart LR
    A[Document from URL] -->|WebBaseLoader| B[500-char chunks<br/>100-char overlap]
    B -->|nomic-embed-text-v1.5| C[(FAISS index)]
    Q[Question] --> R[Retriever<br/>top 20 chunks]
    C --> R
    R --> L[Llama 3.1 8B Instant<br/>on Groq]
    Q --> L
    L --> ANS[Answer]
```

- **Load:** `WebBaseLoader` downloads one document from a URL.
- **Split:** `RecursiveCharacterTextSplitter` makes chunks of 500 characters with 100 characters overlap. Each chunk gets an ID.
- **Embed and index:** `nomic-ai/nomic-embed-text-v1.5` creates the embeddings, and FAISS stores them.
- **Retrieve and answer:** the retriever returns the 20 most similar chunks, and `RetrievalQA` sends them with the question to the Groq model (temperature 0.5).

## Example and limitation
The saved run asks "what is data science". The speech does not mention data science, so the saved answer comes from the model's general knowledge, not from the document. Questions about the speech (for example "What did the president say about Ukraine?") use the retrieved text. The notebook has no evaluation of answer quality, and it works with one document at a time. To use another document, change the URL in the loader cell.

## Project structure
```
.
├── notebooks/
│   └── rag-chatbot.ipynb
├── README.md
└── requirements.txt
```

## Run locally
You need a Groq API key (https://console.groq.com). A Hugging Face token is optional.

```bash
git clone https://github.com/anuragduttaind/rag-chatbot.git
cd rag-chatbot
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export GROQ_API_KEY=your_groq_key
export HF_TOKEN=your_hugging_face_token   # optional
jupyter notebook notebooks/rag-chatbot.ipynb
```

The notebook was first run in Google Colab. The first cell installs the same packages there. The embedding model (about 550 MB) is downloaded on the first run.

## Tech stack
Python, LangChain, FAISS, Hugging Face sentence-transformers, Groq (Llama 3.1 8B Instant), Jupyter
