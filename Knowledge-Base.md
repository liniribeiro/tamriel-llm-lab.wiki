### Embeddings
 
A mapping of aa text compressed into some n-dimensional vector:

![image](https://github.com/user-attachments/assets/40fe3a07-92c7-456e-a62f-401c9b3dec7a)

Who is responsible for this mapping is a neural network, like **BERT**.

BERT is a transformer-based encoder, this encoder was trained on a huge number of text-based tasks, like classification, clustering, token classification etc..  and due this massive amount of training, these encoders have found an optimal mapping to compress these text into  vector representations, conserving its semantic meaning.


### LLMs answers

- documents -> decompose smaller chunks -> use the chunks to create the embeddings of each -> store them into a database that stores vectors and documents (vector stores or [vector DB](https://www.pinecone.io/learn/vector-database/))


**Creation of chunks:**

![image](https://github.com/user-attachments/assets/91bba143-895e-4b62-8d41-2ad0e5f67a95)
after creating the chunks we save them to keep metadata (data about our data)
metadata will contain wich chunks belongs to wich document, the page number etc..
dummy example of an metadata: 
`{
    'doc1': [
        {
            'chunk1': {
                'start page number': 1,
                'end page number': 1
            }
        }
    ],

    'doc2': [
        {
            'chunk1': {
                'start page number': 13,
                'end page number': 13
            },
            'chunk2': {
                'start page number': 13,
                'end page number': 14
            },

        }
    ],
    
}`

These metadata is very important during the time of retrieval and "devectorising" these embedding back to text and providing text as context. 

**Make embeddings from these chunks:**

![image](https://github.com/user-attachments/assets/e09147a1-c500-4a61-8aca-e6690356fa98)

All these chunks go to our embedding layer(neural network) and stores this mapping to a vector database (`{chunk : embedding}`).

After that, our documents are indexed and can be retrieved easily when queried

Diagram example of the overall picture from creation to retrieval: 
![image](https://github.com/user-attachments/assets/89b5aa6f-6dad-4a71-a26d-b1acc3b97c39)

> [!IMPORTANT]  
> Click at the image to Zoom in.

[ ![](https://github.com/user-attachments/assets/5a9875c9-6991-4020-a4a1-41ba29d3a66a) ](https://github.com/user-attachments/assets/5a9875c9-6991-4020-a4a1-41ba29d3a66a)

### Vector DBS

Vector databases are powerful tools that store and index high-dimensional vectors, allowing for **efficient similarity search and retrieval**. 

**FAISS (Facebook AI Similarity search)**
- open-source vector database
- excels in handling large-scale vector datasets and performs blazing-fast similarity searches
- quick and accurate nearest-neighbor search
- FAISS + Langchain = efficiently find relevant contexts from vast numbers of document providing precise answers.

**Chroma**
- created by airbnb 
- optimized for similarity search in high-dimentional spaces  
- Chroma + Langchain = LLMs can benefit from its capabilities and enhance their question-answering tasks

**PineCone**
- cloud-native vector database designed for similarity search
- Focus in real-time search and recommendations
- PineCone + Langchain: gain ability to efficiently index and retrieve vector embeddings


Those vectors databases are key components in the knowledge retrieval architecture for LLMs. 
They enable efficient storage, indexing and retrieval of high-dimentional vectors, empowering LLMs to find and utilize the right context to provide correct and contextually relevant answers to complex queries. 


## Useful Links
- [Vector databases](https://www.pinecone.io/learn/vector-database/)
- [Knowledge Retrieval Architecture for LLM’s](https://mattboegner.com/knowledge-retrieval-architecture-for-llms/)
- [Knowledge base and retrieval augmented llms](https://cismography.medium.com/knowledge-bases-and-retrieval-augmented-llms-a-primer-c054db532b91)
- [Building knowledge base](https://cismography.medium.com/building-a-knowledge-base-for-custom-llms-using-langchain-chroma-and-gpt4all-950906ae496d)
- [Vector Databases with AWS](https://aws.amazon.com/what-is/vector-databases/)