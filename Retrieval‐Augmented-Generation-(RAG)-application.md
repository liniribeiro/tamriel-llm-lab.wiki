# RAG System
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


# Components that can be plugged in into a RAG system 

### 🧱 Embeddings 
Embeddings convert text into dense numerical vectors that capture meaning, so similar texts are close together in vector space.
Used for: 
- Comparing semantic similarity between questions and documents.
- Indexing documents for fast retrieval in a vector database.

Options:
| Tool/Model                | Provider           | Notes                                           |
|---------------------------|--------------------|-------------------------------------------------|
| OpenAIEmbeddings          | OpenAI             | Fast, accurate for general English              |
| HuggingFace Transformers  | HuggingFace        | Many open-source models like all-MiniLM         |
| BedrockEmbeddings         | Amazon Bedrock     | Uses Amazon Titan or other hosted models        |
| CohereEmbeddings          | Cohere             | High performance, especially in semantic search |


### 🗃️ Vector Database 
Stores the embeddings so you can efficiently search by similarity. Think of it as a database for vector data.

Used for: 
- Storing document vectors.
- Retrieving top-k similar documents given a query vector.

Options: 
| Vector DB   | Hosted/Local | Notes                                           |
|-------------|--------------|-------------------------------------------------|
| FAISS       | Local        | Fast, offline option (by Facebook/Meta)         |
| Pinecone    | Hosted       | Fully managed, scalable, high performance       |
| Weaviate    | Both         | Supports metadata filtering + REST/GraphQL      |
| Chroma      | Local        | Simple, great for prototyping                   |
| OpenSearch  | Hosted (AWS) | Traditional + vector search capabilities        |

### 🤖 LLM (Large Language Model)
The model that generates answers, using the question and the documents retrieved by the retriever.

Used for:
- Summarizing or combining retrieved information.
- Answering user queries in natural language.
- Performing reasoning or ranking.

Populat LLMs:

| Model                                       | Provider    | Notes                                      |
|---------------------------------------------|-------------|--------------------------------------------|
| GPT-4, GPT-3.5                              | OpenAI      | Industry standard, accurate and fluent     |
| Claude                                      | Anthropic   | Strong at summarization and safety         |
| Mistral, Mixtral                            | HuggingFace | Open source, performant for many tasks     |
| LLaMA                                       | Meta        | Open-source models (via HuggingFace, etc.) |
| Bedrock (Anthropic, Mistral, Cohere, etc.)  | AWS         | One interface, many models                 |

### 🔁 Frameworks / Orchestration Tools
These help wire everything together (embeddings + retriever + LLM) into a cohesive pipeline
Used for: 
- Building RAG pipelines easily
- Defining chains, memory, context injection, prompt templates

Common libraries: 

| Tool        | Purpose                                          |
|-------------|--------------------------------------------------|
| LangChain   | Modular pipelines for RAG, agents, tools         |
| LlamaIndex  | Focused on document indexing & RAG               | 
| Haystack    | Enterprise search & question answering framework |

### 📏 Evaluation Tools

Measure how well your RAG system is working

Used for: 
- Assessing the relevance, faithfulness, and fluency of answers
- Debugging whether the retriever or LLM is underperforming.

Options: 

| Tool        | Notes                                                     |
|-------------|-----------------------------------------------------------|
| RAGAS       | Automated RAG evaluation (retrieval + generation quality) |
| BLEU/ROUGE  | Standard metrics (less used in modern semantic tasks)     |
| Human Eval  | Manual review of output quality                           |



### Simple flow
> [!IMPORTANT]  
> Click at the image to Zoom in.

[![](https://github.com/user-attachments/assets/174cf8d8-1a66-4856-82e3-f42a13971817))](https://github.com/user-attachments/assets/174cf8d8-1a66-4856-82e3-f42a13971817)

