Overview:

This project focuses on sentiment analysis of Twitter data using Deep Learning and Natural Language Processing (NLP) techniques. The system classifies tweets into positive and negative sentiments by applying multiple neural network architectures, including Artificial Neural Networks (ANN), Convolutional Neural Networks (CNN), and Long Short-Term Memory (LSTM) networks.
The project uses the Sentiment140 Twitter dataset and pre-trained GloVe embeddings to improve semantic understanding of text data. Various preprocessing techniques such as text cleaning, stopword removal, stemming, tokenization, and sequence padding are applied before training the models.
The main objective of this project is to compare the performance of different deep learning architectures for sentiment classification and analyze their effectiveness on real-world Twitter data.

Features:

Twitter sentiment classification using Deep Learning
NLP preprocessing pipeline for text cleaning
Tokenization and sequence padding
Integration of GloVe word embeddings
Implementation of ANN, CNN, and LSTM models
Model evaluation using accuracy and loss metrics
Visualization of training and validation performance
Comparative analysis of multiple architectures

Technologies Used:

Python
TensorFlow / Keras
NumPy
Pandas
Matplotlib
Seaborn
NLTK
Scikit-learn
 
Dataset:

The project uses the Sentiment140 Twitter Dataset, which contains approximately 1.6 million tweets labeled according to sentiment polarity.
Dataset Features
Tweet text
Sentiment labels
Tweet metadata
The dataset is preprocessed before training to improve model performance and remove noisy data.

NLP Preprocessing Steps:

The following preprocessing techniques are applied to the tweets:
Lowercase conversion
HTML tag removal
URL removal
Username and hashtag cleaning
Removal of special characters
Stopword removal
Word stemming using Porter Stemmer
Tokenization
Sequence padding
These preprocessing steps help improve the quality of input data for deep learning models.

Word Embeddings:

This project uses GloVe Twitter Embeddings to convert words into dense vector representations.
GloVe embeddings help the model understand:
semantic similarity between words
contextual meaning
relationships between terms in tweets
Pre-trained embeddings significantly improve model learning and performance compared to random embeddings.

Deep Learning Models:

Artificial Neural Network (ANN):

The ANN model uses:
Embedding Layer
Flatten Layer
Dense Output Layer
This model serves as a baseline architecture for sentiment classification.

Convolutional Neural Network (CNN):

The CNN model includes:
Embedding Layer
Conv1D Layer
Global Max Pooling
Dense Output Layer
CNN helps capture important local textual features and patterns within tweets.

Long Short-Term Memory (LSTM):

The LSTM model consists of:
Embedding Layer
LSTM Layer
Dense Output Layer
LSTM networks are effective in handling sequential text data and understanding contextual dependencies in sentences.

Model Evaluation:

The models are evaluated using:
Accuracy
Loss
Training vs Validation Performance Graphs
Visualization graphs are generated using Matplotlib to compare model performance across epochs.

Future Improvements:
Add Streamlit web application
Deploy model using Flask or FastAPI
Integrate Transformer models like BERT
Improve accuracy using hyperparameter tuning
Add real-time Twitter sentiment monitoring


Learning Outcomes:

Through this project, the following concepts were explored:

Natural Language Processing (NLP)
Text preprocessing techniques
Word embeddings
Deep Learning for text classification
CNN and LSTM architectures
Model evaluation and visualization
