<div align="center">

# RAG Chatbot with Flowise

**A no-code Retrieval-Augmented Generation chatbot that answers questions about your uploaded documents.**

![Flowise](https://img.shields.io/badge/Flowise-chatflow-4F46E5)
![Mistral AI](https://img.shields.io/badge/Mistral%20AI-mistral--tiny-FA520F)
![Gemini Embeddings](https://img.shields.io/badge/Gemini-embedding--001-8E75B2?logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Conversational%20Retrieval%20QA-1C3C3C?logo=langchain&logoColor=white)

</div>

---

## Overview

This project is a Retrieval-Augmented Generation (RAG) chatbot built visually in [Flowise](https://flowiseai.com/). Uploaded files are split into chunks, embedded with Google Gemini embeddings and stored in an in-memory vector store. When a user asks a question, the most relevant chunks are retrieved and passed to a Mistral AI chat model, which answers using only that context while keeping track of the conversation.

The complete chatflow is exported as `RAG AI Chatflow.json`, so it can be imported into any Flowise instance.

## Features

- Question answering grounded in uploaded documents
- Semantic search with Gemini embeddings (`gemini-embedding-001`)
- Chunking with a recursive character text splitter (chunk size 1000, overlap 200)
- Conversational memory (buffer memory) for follow-up questions
- Follow-up questions are rephrased into standalone questions before retrieval
- A strict response prompt: the bot answers only from the provided context and replies "Hmm, I'm not sure" when the context has nothing relevant
- Streaming responses

## How it works

```mermaid
flowchart LR
    F[File Loader] --> S[Recursive Character<br/>Text Splitter]
    S --> V[(In-Memory<br/>Vector Store)]
    E[Gemini Embeddings] --> V
    V -->|retriever| Q[Conversational<br/>Retrieval QA Chain]
    M[ChatMistralAI<br/>mistral-tiny] --> Q
    B[Buffer Memory] --> Q
    Q --> A[Answer]
```

| Node | Configuration |
| --- | --- |
| File Loader | Loads documents per page |
| Recursive Character Text Splitter | `chunkSize: 1000`, `chunkOverlap: 200` |
| Google Gemini Embedding | `gemini-embedding-001`, task type `RETRIEVAL_DOCUMENT` |
| In-Memory Vector Store | Stores and retrieves the embedded chunks |
| ChatMistralAI | `mistral-tiny`, temperature `0.9`, streaming on |
| Buffer Memory | Memory key `chat_history` |
| Conversational Retrieval QA Chain | Custom rephrase and response prompts |

## Screenshots

### Chatflow

![Flowise chatflow](screenshots/Screenshot%202026-05-30%20135836.png)

### Chatbot answering from an uploaded file

![Chatbot demo](screenshots/Screenshot%202026-05-30%20140051.png)

## Tech stack

- **Flowise** - visual LLM orchestration (LangChain-based)
- **Mistral AI** - chat model
- **Google Gemini** - embeddings
- **In-Memory Vector Store** - retrieval
- **Conversational Retrieval QA Chain** with Buffer Memory

## Project structure

```
rag_chatbot_flowise/
├── RAG AI Chatflow.json     # Exported Flowise chatflow
├── screenshots/
│   ├── Screenshot 2026-05-30 135836.png   # Chatflow canvas
│   ├── Screenshot 2026-05-30 140051.png   # Chat demo
│   └── placeholder.txt
└── README.md
```

## Getting started

### Prerequisites

- Node.js 18+ (to run Flowise locally) or access to a Flowise instance
- A Mistral AI API key
- A Google AI (Gemini) API key

### Installation

```bash
git clone https://github.com/datrisaladi/rag_chatbot_flowise.git
cd rag_chatbot_flowise

npm install -g flowise
npx flowise start
```

Flowise starts on `http://localhost:3000` by default.

### Configuration

The exported chatflow does not include any API keys. After importing it, create credentials in Flowise and select them on the matching nodes:

| Node | Credential |
| --- | --- |
| ChatMistralAI | Mistral AI API key |
| Google Gemini Embedding | Google Generative AI API key |

### Usage

1. Open Flowise and create a new chatflow.
2. Use **Load Chatflow** (settings menu) to import `RAG AI Chatflow.json`.
3. Attach your credentials to the Mistral and Gemini nodes.
4. Upload a document in the **File Loader** node.
5. Save the chatflow and use **Upsert** (database icon) to embed the document into the vector store.
6. Open the chat panel and ask questions about the document.

Because the vector store is in memory, documents need to be upserted again after Flowise restarts.

## Roadmap

- Show source citations with each answer
- Support multiple documents at once
- Switch to a persistent vector store
- Improve the chat UI and add agentic workflows
- Study assistant features

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request.

## License

No license has been chosen yet.

## Author

**Datri Saranya Saladi** - B.Tech CSE (AI/ML), VIT-AP

- GitHub: [@datrisaladi](https://github.com/datrisaladi)
- Portfolio: [datri.dev](https://datri.dev)
- LinkedIn: [datri-saranya-saladi](https://www.linkedin.com/in/datri-saranya-saladi/)
