### Feature Extraction Fine-Tuning using BERT for Sentiment Analysis

## Project Overview

This project demonstrates how to use a pretrained transformer model, BERT, for sentiment analysis using the concept of Feature Extraction Fine-Tuning.

The system predicts whether a movie review is:

Positive
Negative

Instead of training a transformer from scratch, we reuse BERT’s already learned language understanding and train only a small classification layer on top of it.

---

## Objective of the Project

The main objective of this project is to understand:

how transformers process language
how pretrained models can be reused
how sentence embeddings work
how classification is performed using transformer outputs
what feature extraction fine-tuning means in practice

This project focuses more on understanding the internal workflow of transformers rather than achieving high accuracy.

### What is BERT?

BERT (Bidirectional Encoder Representations from Transformers) is a pretrained transformer model developed for understanding language context.

BERT was trained on massive text datasets and already understands:

- grammar
- sentence structure
- contextual meaning
- semantic relationships between words

Because of this pretrained knowledge, we do not need to train a language model from zero.

---

## Project Workflow

The complete workflow of the project is:

Input Review
      ↓
Tokenization
      ↓
BERT Processing
      ↓
CLS Embedding Extraction
      ↓
Classification Layer
      ↓
Positive / Negative Prediction

### Step 1 — Creating the Dataset

The project begins with a small movie review dataset containing:

review text
sentiment labels

Each review is assigned:

Positive label
Negative label

Example:

“I love this movie” → Positive
“This film was terrible” → Negative

The dataset is intentionally small because the focus of the project is understanding transformer workflows.

### Step 2 — Tokenization

Transformers cannot directly understand raw text.

The tokenizer converts:

sentence → tokens → token IDs

For example:

"I love AI"

becomes:

["i", "love", "ai"]

and then numerical IDs are assigned to each token.

BERT also adds special tokens:

[CLS] → represents the entire sentence
[SEP] → marks sentence separation

Final transformed input becomes:

[CLS] i love ai [SEP]

### Step 3 — Passing Data into BERT

The tokenized sentence is passed into the pretrained BERT model.

Inside BERT:

embeddings are created
positional information is added
self-attention mechanisms process relationships between words
transformer encoder layers generate contextual understanding

Every word receives a contextual embedding.

This means:

the meaning of a word changes depending on surrounding words

### Step 4 — Understanding Contextual Embeddings

Unlike traditional embeddings, BERT embeddings are contextual.

Example:

bank

in:

“river bank”
“bank account”

gets different embeddings because the surrounding context changes.

This contextual understanding is one of the biggest strengths of transformers.

### Step 5 — Understanding the CLS Token

One of the most important concepts in this project is the [CLS] token.

BERT places [CLS] at the beginning of every sentence.

During self-attention:

all words interact with each other
CLS gathers information from the entire sentence

After processing, the CLS embedding becomes:

a numerical summary of the complete sentence

This vector contains:

sentiment information
semantic meaning
contextual understanding

The CLS embedding is later used for classification.

### Step 6 — Freezing BERT

This is the core concept of Feature Extraction Fine-Tuning.

All BERT parameters are frozen.

This means:

- embeddings are frozen
- attention weights are frozen
- transformer layers are frozen
- no internal BERT learning happens

BERT acts only as:

a feature extractor

It generates meaningful sentence embeddings without changing its own knowledge.

🌟 Why Freeze BERT?

BERT already contains powerful language understanding learned during pretraining.

Instead of retraining the entire transformer:

- we reuse BERT’s knowledge
- training becomes faster
- computation becomes cheaper
- less data is required

This approach is useful when:

- dataset is small
- computational resources are limited
- rapid prototyping is needed

### Step 7 — Classification Layer

A small neural network layer is added after BERT.

Its job is simple:

- take the CLS embedding
- decide whether sentiment is positive or negative

The classifier learns patterns such as:

positive sentence embeddings
negative sentence embeddings

This is the only trainable part of the project.

### Step 8 — Understanding Loss Function

The model prediction is compared with the correct label.

The difference between predicted output and actual output is measured using a loss function.

Loss represents:

how wrong the model prediction is

High loss: poor prediction

Low loss: better prediction

The goal of training is to reduce loss.

### Step 9 — Understanding the Optimizer

The optimizer updates model weights during training.

In this project:

only classifier weights are updated
BERT weights remain unchanged

The optimizer uses gradients from backpropagation to improve predictions over time.

Its goal is to minimize prediction error

### Step 10 — Training Process

During each training epoch:

- reviews are passed through BERT
- CLS embeddings are generated
- classifier predicts sentiment
- loss is calculated
- optimizer updates classifier weights

This process repeats multiple times until the classifier improves.

### Step 11 — Testing the Model

After training, the system is tested on unseen movie reviews.

Example predictions:

I really loved this film ---> Positive
This was the worst movie ever ---> Negative
The story line was not at all unique ---> Negative
The direction and visuals were fabulous ---> Positive

The classifier successfully uses BERT embeddings to predict sentiment.

---

## Key Concepts Learned

This project demonstrates:

- transformer-based NLP pipelines
- tokenization
- contextual embeddings
- self-attention-based language understanding
- CLS token representation
- feature extraction fine-tuning
- classification using transformer embeddings
- loss functions
- optimizers
- training workflows

---