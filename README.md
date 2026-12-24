# AI Chatbot – Intent Classification with PyTorch

A simple AI chatbot built with **Python**, **PyTorch**, and **NLTK**. The chatbot uses Natural Language Processing (NLP) and a neural network to recognize user intentions and provide predefined responses.

## ⚠️ Disclaimer

**This is not my original project.** I am using this project for educational, exploration, and study purposes to understand how AI chatbots work and how to implement basic Natural Language Processing and neural networks with Python and PyTorch.

All credit for the original project and its materials belongs to their respective creator(s).

## 📌 Features

- Text tokenization and lemmatization using NLTK.
- Bag of Words (BoW) text representation.
- Intent classification using a neural network.
- Model training with PyTorch.
- Saving and loading trained model weights.
- Predefined responses based on recognized intents.
- Function mappings for executing Python functions based on predicted intents.

## 🛠️ Technologies Used

- **Python** – Main programming language.
- **PyTorch** – Neural network implementation and training.
- **NLTK** – Natural Language Processing.
- **NumPy** – Numerical operations.
- **JSON** – Storing chatbot intents, patterns, and responses.

## 📂 Project Structure

```text
AI-Chatbot-Intent-Classification/
│
├── main.py              # Main chatbot implementation
├── intents.json         # Intents, patterns, and responses
├── chatbot_model.pth    # Saved model weights
├── dimensions.json      # Model input/output dimensions
└── README.md            # Project documentation
```

## ⚙️ Installation

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd AI-Chatbot-Intent-Classification
```

3. Install the required libraries:

```bash
pip install torch nltk numpy
```

4. Download the required NLTK resources:

```python
import nltk

nltk.download('punkt')
nltk.download('wordnet')
```

Depending on your NLTK version, you may also need:

```python
nltk.download('punkt_tab')
```

## ▶️ Running the Project

Run the main Python file:

```bash
python main.py
```

The chatbot will train its neural network and then ask you to enter a message.

To exit the conversation, type:

```text
/quit
```

## 🧠 How It Works

The chatbot follows several steps:

1. **Tokenization:** Splits input text into individual words.
2. **Lemmatization:** Converts words to their base forms where possible.
3. **Bag of Words:** Converts text into a numerical vector.
4. **Neural Network:** Processes the vector and predicts the user's intent.
5. **Response Selection:** Selects a predefined response associated with the predicted intent.
6. **Function Mapping:** Can execute a Python function when a particular intent is recognized.

## 📚 What I Am Learning

Through exploring this project, I aim to understand:

- How basic NLP works.
- How text can be converted into numerical representations.
- How neural networks classify text.
- How PyTorch handles model training and inference.
- How to structure a simple AI chatbot in Python.

## 📄 License and Credits

This repository is maintained for personal educational purposes. It is not presented as my original work.

Please refer to the original creator's repository and license for attribution and usage permissions.

---

**Purpose:** Learning, experimentation, and understanding the fundamentals of AI chatbots.