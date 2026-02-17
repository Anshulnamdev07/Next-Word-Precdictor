
Next Word Predictor using LSTM (RNN)


This project implements a Next Word Prediction System using Recurrent Neural Networks (RNN) with Long Short-Term Memory (LSTM) architecture.
The model learns language patterns from text data and predicts the most probable next word based on a given input sequence.

Next word prediction is widely used in applications like:

Auto-complete keyboards

Chatbots

Text generation systems

Search engines

Smart writing assistants

🎯 Objective

The main objective of this project is to:

Understand sequence modeling using Deep Learning

Implement LSTM networks for Natural Language Processing (NLP)

Predict the next word from a given sentence context

🛠️ Technologies Used

Python

TensorFlow / Keras

NumPy

Pandas

NLTK

Matplotlib

Jupyter Notebook

📂 Dataset

The dataset used in this project is text data taken from:

NLTK Gutenberg Corpus (Shakespeare Text)

The text data is preprocessed and converted into sequences for training the LSTM model.

⚙️ Project Workflow
1️⃣ Data Collection

Load text dataset using NLTK

Save raw text into file

2️⃣ Data Preprocessing

Convert text to lowercase

Remove unwanted characters

Tokenization

Create vocabulary

Generate input sequences

3️⃣ Sequence Preparation

Convert words into numerical format

Apply padding to maintain equal sequence length

Split data into input (X) and output (y)

4️⃣ Model Building

The model architecture includes:

Embedding Layer

LSTM Layer

Dense Layer with Softmax activation

5️⃣ Model Training

Loss Function: Categorical Crossentropy

Optimizer: Adam

Model trained on text sequences

6️⃣ Prediction

User inputs a sentence, and the model predicts the next most likely word.

🧠 Model Architecture
Embedding Layer
        ↓
LSTM Layer
        ↓
Dense Layer (Softmax)

📊 Results

The model successfully learns sentence patterns.

Generates meaningful next-word predictions after training.

Performance improves with larger datasets and more epochs.

🚀 How to Run the Project
Step 1: Clone Repository
git clone https://github.com/your-username/next-word-predictor.git
cd next-word-predictor

Step 2: Install Dependencies
pip install -r requirements.txt

Step 3: Run Notebook / Script
jupyter notebook

💡 Example

Input:

To be or not to


Predicted Output:

be

📈 Future Improvements

Use larger datasets for better accuracy

Implement GRU and Transformer comparison

Deploy using Flask or Streamlit

Add web interface for real-time prediction

🤝 Contribution

Contributions are welcome! Feel free to fork the repository and submit pull requests.

👨‍💻 Author

Anshul Namdebv
MCA Final Year | Data Science & Machine Learning Enthusiast

⭐ If you like this project

Give it a ⭐ on GitHub!
