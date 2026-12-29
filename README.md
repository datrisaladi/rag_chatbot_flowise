<div align="center">

# RAG Chatbot with Flowise

**A chatbot that answers questions about a document you upload, built in Flowise without writing code**

[![Follow @datrisaladi](https://img.shields.io/badge/Follow-@datrisaladi-181717?style=for-the-badge&logo=github)](https://github.com/datrisaladi)
[![Star this repo](https://img.shields.io/badge/Star-this%20repo-e3b341?style=for-the-badge&logo=github)](https://github.com/datrisaladi/rag_chatbot_flowise)

[![Flowise](https://img.shields.io/badge/Flowise-chatflow-4F46E5)](https://github.com/FlowiseAI/Flowise)
[![Mistral AI](https://img.shields.io/badge/Mistral%20AI-mistral--tiny-FA520F)](https://mistral.ai/)
[![Gemini](https://img.shields.io/badge/Gemini-embedding--001-8E75B2?logo=googlegemini&logoColor=white)](https://ai.google.dev/)

[Features](#features) •
[How it works](#how-it-works) •
[Quick start](#quick-start) •
[Limitations](#limitations)

<img src="screenshots/Screenshot%202026-05-30%20140051.png" width="85%" alt="The chatbot listing exam, reporting and gate closing times for three shifts from an uploaded file">

</div>

## Overview

Finding one detail in a long document is slow. With this chatbot you upload the file and ask in plain language, and it looks up the most relevant passages before answering (retrieval-augmented generation, or RAG). The whole flow is one exported file, `RAG AI Chatflow.json`, that you can import into [Flowise](https://github.com/FlowiseAI/Flowise).

> **Bottom line:** the screenshot above shows it listing exam timings from an uploaded file. Answer quality has not been measured, and the document index is kept in memory, so it is lost when Flowise stops.

## Features

- Answers questions from the document you upload
- Remembers the chat, so follow-up questions work
- Is told to reply "Hmm, I'm not sure" when the document has nothing relevant
- Shows the answer as it is being written (streaming)
- Can be changed on the Flowise canvas without code

## How it works

```mermaid
flowchart LR
    F["File Loader"] --> V[("In-Memory<br/>Vector Store")]
    S["Text Splitter"] --> F
    E["Gemini Embedding"] --> V
    V -->|"matching chunks"| Q["Conversational<br/>Retrieval QA Chain"]
    M["MistralAI<br/>mistral-tiny"] --> Q
    B["Buffer Memory"] --> Q
    Q --> A["Answer"]
```

1. **Split:** the file is cut into chunks of up to 1000 characters, with 200 characters of overlap.
2. **Embed:** Gemini turns each chunk into a vector, which goes into the in-memory store.
3. **Rephrase:** a follow-up question is rewritten so that it makes sense without the earlier chat.
4. **Retrieve:** the store returns the chunks closest to the question.
5. **Answer:** Mistral writes a reply from those chunks.

### Node settings

| Node | Settings in the exported file |
|---|---|
| File Loader | PDFs are loaded one document per page |
| Recursive Character Text Splitter | Chunk size `1000`, overlap `200` |
| Google Gemini Embedding | `gemini-embedding-001`, task type `RETRIEVAL_DOCUMENT` |
| In-Memory Vector Store | Top K left empty (the node's default is 4) |
| MistralAI | `mistral-tiny`, temperature `0.9`, streaming on |
| Buffer Memory | Memory key `chat_history` |
| Conversational Retrieval QA Chain | Custom rephrase and response prompts, source documents off |

<p align="center">
  <img src="screenshots/Screenshot%202026-05-30%20135836.png" width="85%" alt="The seven connected nodes on the Flowise canvas">
</p>

## Quick start

**You need:**

- Node.js, in a version supported by [Flowise](https://github.com/FlowiseAI/Flowise), or access to a running Flowise instance
- A [Mistral AI](https://console.mistral.ai/) API key
- A [Google Gemini](https://aistudio.google.com/) API key

These commands are the same on Windows, macOS and Linux:

```bash
git clone https://github.com/datrisaladi/rag_chatbot_flowise.git
cd rag_chatbot_flowise
npm install -g flowise
npx flowise start
```

Open `http://localhost:3000`, then:

1. Create a new chatflow, open the settings menu and choose **Load Chatflow**. Select `RAG AI Chatflow.json`.
2. On the **MistralAI** node, add a credential with your Mistral key.
3. On the **Google Gemini Embedding** node, add a credential with your Gemini key.
4. Upload your document in the **File Loader** node and save the chatflow.
5. Click the green database button to upsert (index) the document.
6. Open the chat with the purple button and ask a question.

You should get an answer based on your file. The export contains no API keys and no document, so steps 2 to 4 are required.

## Project structure

```
rag_chatbot_flowise/
├── RAG AI Chatflow.json                    Exported chatflow to import into Flowise
├── screenshots/
│   ├── Screenshot 2026-05-30 135836.png    Chatflow canvas
│   ├── Screenshot 2026-05-30 140051.png    Chat example
│   └── placeholder.txt                     Unused temporary file
└── README.md
```

## Limitations

- The index is in memory only. After Flowise restarts, the document has to be embedded again.
- Staying inside the document is only an instruction in the prompt. The model can still make mistakes, and a temperature of 0.9 makes its wording less predictable.
- Answers do not show which page or passage they came from.
- The file's text goes to Google for embedding, and the matching chunks go to Mistral. Do not upload private documents unless you are fine with that.
- There is no test set, so accuracy is unknown.

## Troubleshooting

| Problem | Fix |
|---|---|
| The bot says "Hmm, I'm not sure" to everything | Check that a file is uploaded and that you upserted it after the last restart. |
| A credential error when you upsert or chat | Select your own credentials on both the MistralAI and Gemini nodes. |

## Next steps

- [ ] Show the source passages with each answer
- [ ] Support several documents at once
- [ ] Switch to a persistent vector store

## Author

**Datri Saranya Saladi** ([@datrisaladi](https://github.com/datrisaladi)), [datri.dev](https://datri.dev)

## Acknowledgements

- [Flowise](https://github.com/FlowiseAI/Flowise) for the visual builder and its nodes
- [Mistral AI](https://mistral.ai/) for the chat model
- [Google Gemini](https://ai.google.dev/) for the embedding model

## License

No license chosen yet. Please ask before reusing it.
