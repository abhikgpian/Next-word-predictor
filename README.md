# LSTM Next Word Predictor

A deep learning project that uses Long Short-Term Memory (LSTM) neural networks to predict the next word in a sequence. This project demonstrates natural language processing capabilities using TensorFlow and Keras.

## 🚀 Features

- **LSTM-based Text Generation**: Uses a dual-layer LSTM architecture for sequence prediction
- **Word-level Tokenization**: Implements word-level tokenization for text processing
- **Sequence Padding**: Handles variable-length sequences with proper padding
- **Real-time Prediction**: Generates text predictions word by word in real-time
- **Custom Training Data**: Trained on FAQ content for domain-specific predictions

## 📋 Requirements

- Python 3.7+
- TensorFlow 2.x
- NumPy
- Jupyter Notebook (for running the original notebook)

## 🛠️ Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd next_word_predictor_lstm
```

2. Install the required dependencies:

```bash
pip install tensorflow numpy jupyter
```

## 📖 Usage

### Running the Jupyter Notebook

1. Start Jupyter Notebook:

```bash
jupyter notebook
```

2. Open `lstm_project.ipynb` and run all cells to:
   - Load and preprocess the training data
   - Train the LSTM model
   - Generate text predictions

### Model Architecture

The project implements a sequential model with the following layers:

- **Embedding Layer**: Converts word indices to dense vectors (283 vocabulary size, 100 dimensions)
- **LSTM Layer 1**: 150 units for sequence processing
- **LSTM Layer 2**: 150 units for additional sequence learning
- **Dense Layer**: Output layer with softmax activation for word prediction

### Training Process

1. **Data Preprocessing**:

   - Tokenizes the FAQ text using TensorFlow's Tokenizer
   - Creates input sequences for training
   - Pads sequences to uniform length
   - Converts labels to categorical format

2. **Model Training**:

   - Uses categorical crossentropy loss
   - Adam optimizer
   - 100 epochs of training
   - Tracks accuracy metrics

3. **Text Generation**:
   - Takes an input seed text
   - Predicts the next word iteratively
   - Generates coherent text sequences

## 🔧 Model Parameters

- **Vocabulary Size**: 283 unique words
- **Embedding Dimensions**: 100
- **LSTM Units**: 150 per layer
- **Input Sequence Length**: 56 tokens
- **Training Epochs**: 100

## 📊 Example Output

The model can generate text like:

```
Input: "what is the fee"
Output: "what is the fee of the course fee for data science mentorship program dsmp"
```

