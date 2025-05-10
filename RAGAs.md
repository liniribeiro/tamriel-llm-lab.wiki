# RAGAs
It is Evaluation framework for your Retrieval Augmented Generation (RAG) pipelines.

Ragas provides you with the tools based on the latest research for evaluating LLM-generated text to give you insights about your RAG pipeline. Ragas can be integrated with your CI/CD to provide continuous checks to ensure performance.

This framework offer three main features:
1. This framework provides us metric and paradigms that require ground truth labels(eg: context_recall and answer_correctness)
2. Provides tooling for automatic test data generation
3. It provides metrics to evaluate a RAG pipeline component-wise(The Retriever Component and Generator Component) as well as end-to-end.


## Evaluation Metrics
* Retriever Component(Context Precision, Context Recall)
* Generator Component(faithfulness, Answer relevancy)

### Context precision
Context Precision is a metric that evaluates whether all of the ground-truth relevant items present in the contexts are ranked higher or not. Ideally all the relevant chunks must appear at the top ranks. It’s values ranges from 0 to 1.

![image](https://github.com/user-attachments/assets/80f55ada-ac90-4f68-8ce4-952b5e66bf01)

> [!IMPORTANT] 
> This metric basically tells you how much the provided context is useful in arriving at the given answer

Example: 
If the answer contain the information in the query (User question) context, we give 1 otherwise 0. 
> [Context precision](https://docs.ragas.io/en/latest/concepts/metrics/context_precision.html) measures the signal-to-noise ratio of the retrieved context. This metric is computed using the question and the contexts.


### Context Recall 

Context recall measures the extent to which the retrieved context aligns with the annotated answer, treated as the ground truth. It is computed based on the ground truth and the retrieved context, and the values range between 0 and 1, with higher values indicating better performance.

![image](https://github.com/user-attachments/assets/32e5fc23-f4b6-4613-be37-930bcec4f732)

> [!IMPORTANT] 
> To estimate context recall from the ground truth answer, each sentence in the ground truth answer is analyzed to determine whether it can be attributed to the retrieved context or not. In an ideal scenario, all sentences in the ground truth answer should be attributable to the retrieved context.

> [Context recall](https://docs.ragas.io/en/latest/concepts/metrics/context_recall.html) measures if all the relevant information required to answer the question was retrieved. This metric is computed based on the ground_truth (this is the only metric in the framework that relies on human-annotated ground truth labels) and the contexts.

### Faithfulness

Measures the factual accuracy of the generated answer. The number of correct statements from the given contexts is divided by the total number of statements in the generated answer. This metric uses the question, contexts and the answer.

![image](https://github.com/user-attachments/assets/8a1a776e-9b39-4594-9f7b-8341dd089dff)

> [Faithfulness](https://docs.ragas.io/en/latest/concepts/metrics/faithfulness.html) measures the factual accuracy of the generated answer. The number of correct statements from the given contexts is divided by the total number of statements in the generated answer. This metric uses the question, context sand the answer.


### Answer Relevancy 
The evaluation metric, Answer Relevancy, focuses on assessing how pertinent the generated answer is to the given prompt. A lower score is assigned to answers that are incomplete or contain redundant information. This metric is computed using the question and the answer, with values ranging between 0 and 1, where higher scores indicate better relevancy.

> [!IMPORTANT] 
> In other words we can say that how much the generated answer commits it relevancy to the asked query. An answer is deemed relevant when it directly and appropriately addresses the original question. Importantly, our assessment of answer relevance does not consider factuality but instead penalizes cases where the answer lacks completeness or contains redundant details.

To calculate this score, the LLM is prompted to generate an appropriate question for the generated answer multiple times, and the mean cosine similarity between these generated questions and the original question is measured. The underlying idea is that if the generated answer accurately addresses the initial question, the LLM should be able to generate questions from the answer that align with the original question.

>[Answer relevancy](https://docs.ragas.io/en/latest/concepts/metrics/answer_relevance.html) measures how relevant the generated answer is to the question. This metric is computed using the question and the answer. For example, the answer “France is in western Europe.” to the question “Where is France and what is it’s capital?” would achieve a low answer relevancy because it only answers half of the question.