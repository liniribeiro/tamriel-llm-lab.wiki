# Fine-tune LLMs for domain-specific use case

Foundation Models: pre-trained Large Language Models, trained on huge amount of data for multiple tasks
It's the starting point of modern language modeling.
From here we can either fine-tune a model, add prompts, add a knowledge base etc... but all starts with a Foundation model

FMs are not all created equal, some of them could be domain specific, even FM trained on similar datasets can also vary in their response.

**Choosing the right FM is VERY critical for the success of the use case.**

> [!IMPORTANT]  
> In most LLM-based use cases, "variance of outcome" will always be an issue, and get industrial-level performance that balances risk and benefit, you most probably will need to fine-tune the weights of the underlying foundation model to get a production-grade system


### Fine-tune LLMs

For a general text classification task, a popular architecture is a Transformer based text encoder model to het the vector of embedding, followed by a neural net and a supervised classifier for output classification.

Example using BERT model (encoder-only model)

![image](https://github.com/user-attachments/assets/0e596650-3615-4e6d-b9ff-988122f9a48c)

This architecture is powerful but for LLMs, this might not work for two main reasons:
- LLMs has very large number of parameters (it can be very compute intensive)
- Risk of ‘catastrophic forgetting’ where the foundation model loses its underlying memory while retraining

Hence we try a better, optimized and parameter-efficient fine-tuning technique like LoRA (low-Rank Adaptation)
LoRA offers a parameter-efficient alternative to traditional fine-tuning methods for LLMs like LLaMA or Falcon.

LoRA tackles this challenge of large computation by employing a low-rank transformation technique, similar to [PCA](https://github.com/liniribeiro/tamriel-llm-lab/wiki/Text-classification-techniques#pcaprincipal-component-analysis) and [SVD](https://github.com/liniribeiro/tamriel-llm-lab/wiki/Text-classification-techniques#svd-singular-value-decomposition), to approximate the weight matrices of the model with lower-dimensional representations.
This approach allows us to decompose the weight changes during fine-tuning into smaller matrices, significantly reducing the number of parameters that need to be updated. As a result, LoRA can efficiently adapt the model to a target domain and task without incurring excessive computational costs.

- TODO: Continue reading blog post [fine-tune]https://cismography.medium.com/practitioners-guide-to-fine-tune-llms-for-domain-specific-use-case-part-1-4561714d874f




 