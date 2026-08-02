# NLP_Text_augmentation.
# 📝 Text Augmentation using Python & NLTK

## 📌 Overview
This project demonstrates different **Text Augmentation** techniques used in Natural Language Processing (NLP). Text augmentation helps increase the size and diversity of text datasets by generating new variations of existing sentences while preserving their meaning.

These techniques are useful for improving the performance of Machine Learning and Deep Learning models when training data is limited.

---

## 🚀 Features

- 🔁 Synonym Replacement
- ➕ Random Insertion
- 🔀 Random Swap
- ❌ Random Deletion
- 🐍 Implemented in Python
- 📚 Uses the NLTK WordNet dataset

---

## 📂 Project Structure

```
Text_augmentation.ipynb
README.md
```

---

## 🛠️ Technologies Used

- Python 3.x
- NLTK
- WordNet
- Random Module

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/text-augmentation.git
cd text-augmentation
```

Install the required package:

```bash
pip install nltk
```

Download the required NLTK datasets:

```python
import nltk

nltk.download("wordnet")
nltk.download("omw-1.4")
```

---

## 📖 Text Augmentation Techniques

### 1️⃣ Synonym Replacement
Randomly replaces selected words with their synonyms obtained from WordNet.

**Example**

Original:
```
Artificial Intelligence is changing the world.
```

Augmented:
```
Artificial Intelligence is transforming the world.
```

---

### 2️⃣ Random Insertion
Randomly inserts synonyms of existing words into the sentence.

**Example**

Original:
```
AI helps students learn.
```

Augmented:
```
AI greatly helps students learn.
```

---

### 3️⃣ Random Swap
Randomly swaps the positions of two words multiple times.

**Example**

Original:
```
Machine learning improves accuracy.
```

Augmented:
```
Learning machine improves accuracy.
```

---

### 4️⃣ Random Deletion
Deletes words randomly with a specified probability.

**Example**

Original:
```
Python is an easy programming language.
```

Augmented:
```
Python is programming language.
```

---

## ▶️ How to Run

Open the notebook:

```
Text_augmentation.ipynb
```

Run each cell in order.

---

## 📚 Applications

- Natural Language Processing (NLP)
- Sentiment Analysis
- Text Classification
- Chatbots
- Machine Translation
- Question Answering
- Data Augmentation for Deep Learning

---

## 🎯 Future Improvements

- Context-aware augmentation using Transformers
- Back Translation
- Easy Data Augmentation (EDA)
- GPT-based augmentation
- BERT-based word replacement

---

## 👨‍💻 Author

**Pranav Kshirsagar**

AI & Data Science Student

---

## ⭐ If you found this project useful

Please consider giving the repository a ⭐ on GitHub.
