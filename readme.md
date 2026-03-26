Sentiment Analysis using Neural Networks (TensorFlow/Keras)
 Overview

This project demonstrates a simple Sentiment Analysis model built using TensorFlow and Keras.
The model classifies text into:

Positive sentiment (1) 😊
Negative sentiment (0) 😡

It uses a small dataset and a basic neural network for educational purposes.

Features
Text preprocessing using Tokenizer
Sequence padding for uniform input size
Neural network with Embedding layer
Binary classification using Sigmoid activation
Predicts sentiment of new text input
 Technologies Used
Python 
NumPy
TensorFlow / Keras
 Dataset

The dataset contains 6 sample sentences:

Positive Sentences
"I love this product"
"This movie is amazing"
"The service was excellent"
Negative Sentences
"I hate this application"
"This product is very bad"
"The experience was terrible"
 How It Works
1. Text Tokenization
Converts words into numerical form
2. Padding
Ensures all sequences have equal length
3. Model Architecture
Embedding Layer → Converts words into vectors
GlobalAveragePooling → Reduces dimensions
Dense Layer (ReLU) → Learns patterns
Output Layer (Sigmoid) → Produces probability
Training
Loss Function: binary_crossentropy
Optimizer: adam
Epochs: 30
Prediction

Example test input:

"This product is amazing"

Example output:

Prediction: [[0.5074455]]
 Interpretation
Output range: 0 to 1
> 0.5 → Positive
< 0.5 → Negative

0.507 → Slightly positive but low confidence

 How to Run
Install dependencies:
pip install tensorflow numpy
Run the script:
python sentiment_model.py
 Limitations
Very small dataset (only 6 samples)
Low accuracy in real-world scenarios
Model may give uncertain predictions
 Future Improvements
Use larger dataset (e.g., IMDB reviews)
Add LSTM or GRU layers
Improve preprocessing (stopwords, stemming)
Use pretrained embeddings (Word2Vec, GloVe)
Conclusion

This project is a beginner-friendly implementation of sentiment analysis using deep learning.
It helps understand how text is processed and classified using neural networks.

Author

Dinesh Naarayanan