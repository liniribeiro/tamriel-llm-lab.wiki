# PCA(Principal Component Analysis)

PCA can be used in text classification to reduce the dimensionality of high-dimensional feature spaces, making the data more manageable for machine learning algorithms. It transforms a large set of variables into a smaller one, while preserving most of the original information. This can improve classification accuracy and reduce computational cost. 

### How PCA works in text classification:

1. Feature Extraction:
Text data is typically represented as a matrix of word counts, TF-IDF values, or embeddings. This results in a high-dimensional feature space, where each dimension represents a word or feature. 
2. Dimensionality Reduction:
PCA transforms these high-dimensional features into a lower-dimensional space by identifying the principal components (PCs) that capture the most variance in the data. 
3. Classification:
The reduced feature space is then used to train a classification model, such as a Support Vector Machine (SVM) or logistic regression.

### Benefits of using PCA in text classification:

- Reduced Complexity: PCA simplifies the data, making it easier for models to learn patterns and reduce overfitting. 
- Improved Accuracy: By reducing noise and irrelevant features, PCA can improve the accuracy of text classification models. 
- Faster Training: Smaller datasets lead to faster training times for machine learning algorithms. 
- Interpretability: The reduced feature space can be easier to interpret and visualize, providing insights into the underlying structure of the data. 

### Limitations:
- Loss of Information: While PCA preserves variance, it also discards information, potentially affecting accuracy if too many dimensions are removed.
- Not always necessary: In some cases, other dimensionality reduction techniques or feature engineering methods might be more suitable. 

### Example

Imagine you're classifying social media posts based on sentiment (positive, negative, or neutral). You might use TF-IDF to represent each post as a vector of word frequencies. This could result in a high-dimensional space, where each word in your vocabulary is a feature.
 PCA can then be used to reduce this space to a smaller number of principal components that capture the most important aspects of sentiment. 
In summary: PCA is a valuable tool for text classification, especially when dealing with high-dimensional data. It can simplify the data, improve model performance, and reduce computational costs, but it's important to consider the potential loss of information and choose the appropriate number of principal components. 

> [!NOTE]  
> TF-IDF: Term frequency-inverse document frequency (TF-IDF) is a statistical measure that determines how important a word is in a document. It's used in information retrieval, machine learning, and natural language processing (NLP). 


# SVD (Singular Value Decomposition)

Singular Value Decomposition (SVD) is a powerful linear algebra technique used for dimensionality reduction, data compression, and noise reduction in various fields, including machine learning, data mining, and signal processing.

- TODO: read blog post [Singular Value Decomposition for developers](https://medium.com/artificial-intelligence-ai/fordev-singular-value-decomposition-selecting-what-matters-from-text-data-part-1-77bec0748691)

# LoRA(Low-Rank Adaptation)
The parameter-efficient Low-rank adaptation finetuning technique is, in a nutshell, an implicit low-rank transformation technique for large model weight matrices.
The overall idea and concept are related to principal component analysis (PCA) and singular vector decomposition (SVD), where we approximate a high-dimensional matrix or dataset using a lower-dimensional representation. In other words, we try to find a (linear) combination of a small number of dimensions in the original feature space (or matrix) that can capture most of the information in the dataset
