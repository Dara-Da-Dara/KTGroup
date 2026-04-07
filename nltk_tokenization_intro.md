# Introduction to NLTK and Tokenization

## What is NLTK?

**NLTK (Natural Language Toolkit)** is one of the most widely used
Python libraries for **Natural Language Processing (NLP)**.\
It provides tools, datasets, and algorithms that help computers
understand and process human language.

NLTK is commonly used for: - Text preprocessing - Tokenization -
Stemming and Lemmatization - Sentiment Analysis - Text Classification -
Language modeling - Educational purposes and NLP research

NLTK makes it easier to work with **text data** and build NLP
applications.

------------------------------------------------------------------------

# Concept of Token

A **token** is the smallest unit of text used in Natural Language
Processing.

Tokens can represent: - Words - Sentences - Characters - Sub-words

The process of breaking text into tokens is called **Tokenization**.

Example sentence:

Artificial Intelligence is transforming the world.

------------------------------------------------------------------------

# Types of Tokenization

## 1. Sentence Tokenization

Sentence tokenization divides a paragraph into **individual sentences**.

Example:

Input Text:

Artificial Intelligence is transforming the world. AI helps machines
learn from data.

Output:

-   Artificial Intelligence is transforming the world.
-   AI helps machines learn from data.

------------------------------------------------------------------------

## 2. Word Tokenization

Word tokenization divides sentences into **individual words**.

Example:

Input Sentence:

AI is powerful

Output:

-   AI
-   is
-   powerful

------------------------------------------------------------------------

# Installing NLTK

``` python
pip install nltk
```

------------------------------------------------------------------------

# Python Example: Sentence Tokenization

``` python
import nltk
from nltk.tokenize import sent_tokenize

nltk.download('punkt')

text = "Artificial Intelligence is transforming the world. AI helps machines learn from data."

sentences = sent_tokenize(text)

print("Sentence Tokens:")
print(sentences)
```

Output:

    ['Artificial Intelligence is transforming the world.',
     'AI helps machines learn from data.']

------------------------------------------------------------------------

# Python Example: Word Tokenization

``` python
import nltk
from nltk.tokenize import word_tokenize

nltk.download('punkt')

text = "Artificial Intelligence is transforming the world."

words = word_tokenize(text)

print("Word Tokens:")
print(words)
```

Output:

    ['Artificial', 'Intelligence', 'is', 'transforming', 'the', 'world', '.']

------------------------------------------------------------------------

# Python Example: Sentence and Word Tokenization Together

``` python
import nltk
from nltk.tokenize import sent_tokenize, word_tokenize

nltk.download('punkt')

text = '''
Artificial Intelligence is transforming the world.
AI helps machines learn from data.
It is used in healthcare, finance, and education.
'''

sentences = sent_tokenize(text)
print("Sentence Tokens:", sentences)

words = word_tokenize(text)
print("Word Tokens:", words)
```

------------------------------------------------------------------------

# Why Tokenization is Important

Tokenization is the **first step in most NLP pipelines** because:

-   It converts raw text into manageable pieces.
-   It prepares text for further processing.
-   It enables tasks such as sentiment analysis, text classification,
    and machine learning.

------------------------------------------------------------------------

# Summary

-   **NLTK** is a powerful Python library used for Natural Language
    Processing.
-   **Tokenization** is the process of splitting text into smaller units
    called tokens.
-   Tokens can be **sentences or words**.
-   NLTK provides simple functions like:
    -   `sent_tokenize()` for sentences
    -   `word_tokenize()` for words

Tokenization is an essential step in building NLP applications.
