# EEP-596-Social-Media-Sentiment-Analysis

A deep learning project for Twitter sentiment classification using Bidirectional LSTM.

**Course:** EEP596 Deep Learning | **Author:** Zehao Li | **Date:** December 2025

---

## 🎯 Overview

This project classifies tweets into **Positive**, **Negative**, or **Neutral** sentiments using a Bidirectional LSTM model.

- **Dataset:** 1.6M tweets (Sentiment140)
- **Platform:** Google Colab (GPU)

---

## 🚀 Quick Start

**This project runs entirely in Google Colab - no local setup needed!**

1. Open `Sentiment_Analysis_Colab.ipynb` in [Google Colab](https://colab.research.google.com)
2. Enable GPU: Runtime → Change runtime type → GPU
3. Run all cells (Runtime → Run all)
4. Upload your `kaggle.json` when prompted
5. Wait ~100 minutes for training

**That's it!** The model will train and save automatically to your Google Drive.

---

## 📥 Pre-trained Model

Download the trained model:
- [Model & Tokenizer (Google Drive)](YOUR_GOOGLE_DRIVE_LINK_HERE)

---


## 🏗️ Model Architecture

- **Type:** Bidirectional LSTM (2 layers)
- **Embeddings:** GloVe 100d (pre-trained)
- **Parameters:** ~5 million
- **Training Time:** 100 minutes on Colab GPU


---

## 🔑 Requirements

- Google account (for Colab)
- Kaggle API key ([get it here](https://www.kaggle.com/settings))

All Python packages are auto-installed in the notebook.

---

## 💡 Why Colab?

This project uses Google Colab because:
- ✅ Free GPU access
- ✅ No local setup required
- ✅ Pre-installed packages
- ✅ Easy to share and reproduce
- ✅ Automatic cloud storage

---

## 📚 Dataset

**Sentiment140** from Kaggle (1.6M tweets)
- Automatically downloaded via Kaggle API
- Source: https://www.kaggle.com/datasets/kazanova/sentiment140

---

⭐ **Note:** This entire project was completed in Google Colab with no local installation required!

