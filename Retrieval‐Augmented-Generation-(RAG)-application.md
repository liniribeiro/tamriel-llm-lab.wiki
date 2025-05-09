## What is it?
Retrieval-Augmented Generation (RAG) application is a type of AI application that combines information retrieval with text generation to produce more accurate, up-to-date, and grounded responses.

## What RAG Does?
Instead of relying only on a language model’s internal memory (which can be outdated or limited), a RAG system:
1. Retrieves relevant documents from an external data source (like a vector database, website, or knowledge base).
2. Augments the input to the language model with this retrieved context.
3. Generates a response using the language model, grounded in the retrieved documents.

## Why use RAG?
- retrieval: Keeps information fresh, searchable, and scalable.
- generation: Creates natural-sounding, detailed, and tailored responses.
- combining both: Makes the system more reliable, interpretable, and adaptable to specific domains (e.g. finance, health, internal docs).

## Real examples of RAG Applications

- Chatbots with internal knowledge: Answer questions based on a company’s docs or policies.
- Customer support: Pull up relevant documentation or ticket history to assist users.
- Legal and medical assistants: Ground responses in up-to-date case law or clinical guidelines.
- Academic research assistants: Retrieve papers or textbook sections to support answers.

## Common Components

- Retriever: Pulls relevant documents (e.g., using vector similarity).
- Reranker (optional): Sorts or filters retrieved content.
- LLM: Generates the response using the question + retrieved data.
- Evaluation layer (e.g., [RAGAS](https://github.com/explodinggradients/ragas)): Assesses quality of response.
