# Northstar RAG Assistant

## Description
A **no-code Retrieval-Augmented Generation (RAG) project** built with Dify Cloud. It allows users to ask questions about company documents and receive AI-generated answers grounded in the uploaded knowledge base.

## Live Demo
[Try the Northstar RAG Assistant](https://udify.app/chat/EsO9adwrElyAaosf)

## Technology Stack
- **Dify Cloud** – No-code AI application development
- **GPT-5** – Large Language Model (LLM)
- **RAG** – Retrieval-Augmented Generation
- **Hybrid Search** – Combines semantic and keyword retrieval
- **Knowledge Base** – Document storage and retrieval

## Knowledge Base
The assistant uses three sample company documents:

- `Northstar_Employee_Handbook.docx`
- `Northstar_Leave_and_Benefits_Policy.pdf`
- `Northstar_IT_Security_Guide.txt`

## Architecture

![RAG Architecture](architecture/rag_architecture.jpeg)

## How It Works

1. **Document Upload:** Upload company documents into a Dify knowledge base.
2. **Document Processing:** Dify extracts text, splits it into chunks, and creates embeddings.
3. **Knowledge Retrieval:** Hybrid search retrieves relevant document sections based on the user's question.
4. **LLM Processing:** The retrieved context and user question are passed to the language model.
5. **Response Generation:** The assistant generates an answer based on the retrieved information and provides source references.

## Chatflow Walkthrough

The application uses a simple Dify Chatflow:

`User Input → Knowledge Retrieval → LLM → Answer`

- **User Input:** Receives questions from users.
- **Knowledge Retrieval:** Searches the Northstar knowledge base.
- **LLM:** Generates responses using the retrieved context.
- **Answer:** Returns the response to the user.

## Testing

The assistant was tested with questions covering:

- Employee learning allowance.
- IT security and project backups.
- Annual leave entitlement.
- Questions about information not available in the documents.

It was also tested to ensure it does not invent answers when information is missing from the knowledge base.

## Project Structure

```text
Northstar-RAG-Assistant/
│
├── README.md
│
├── screenshots/
│   ├── knowledge_base.png
│   ├── chatflow.png
│   └── chatbot.png
│
└── architecture/
    └── rag_architecture.png
```

## Learning Outcomes

- Understanding the RAG workflow.
- Building a document-based AI assistant.
- Working with knowledge bases and document retrieval.
- Configuring hybrid search.
- Connecting retrieved context to an LLM.
- Testing and deploying a conversational AI application using Dify.

## Author
Kehinde Oluwaseun Agboola [FlyVark AI]

GitHub: [@kenetworkltd-oss](https://github.com/kenetworkltd-oss)
