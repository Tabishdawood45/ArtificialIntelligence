# 🤖 Deep Learning Project: Language Model Exploration

## 👥 Group 3 Members

* Masrur Hasan – [t3hamd00@students.oamk.fi]
* Muhammad Tabish – [t3tamu00@students.oamk.fi]
* Muhammad Shafiq Saif – [t3samu00@students.oamk.fi]
* Ankit Rawat – [t3raan02@students.oamk.fi]
* Ainun Nahar – [t3riai00@students.oamk.fi]
* Mohammod Habib Ullah - [t3ulmo00@students.oamk.fi]
* Abdul Latif Khan- [t3khab01@students.oamk.fi]

---

## 📚 Project Overview

In this project, we explored the lifecycle of Large Language Models (LLMs), from raw data processing to inference. We implemented two distinct approaches:

* **Custom LLM Training:** Training a model from scratch using text extracted from PDF documents.
* **Model Investigation:** Analyzing a pre-trained Keras model to understand weight distribution and iterative token prediction.

---

## 🛠 Phase 1: Pretraining from Scratch

Pretraining is the foundation of any LLM. It involves teaching a model to recognize language patterns by predicting the next token in a sequence using massive datasets.

### 🔄 The Pretraining Pipeline

* **Data Extraction:** Used `pdfplumber` to extract raw text from PDF course books.
* **Tokenization:** Converted text into numerical IDs using OpenAI’s `tiktoken` library (GPT-2 encoding).
* **Data Structuring:** Used a **context length of 100 tokens** ("working memory") so the model can use previous tokens to predict the next one.
* **Neural Network Training:** Tested multiple architectures including:

  * **GRU (Gated Recurrent Units)**
  * **Conv1D layers**

---

## 🔬 Phase 2: Model Architecture & Inference

During this phase, we transitioned from training to **inference**, where a trained ("frozen") model generates new text.

### 🔁 Recurrent vs. Convolutional Layers

* **GRU Model:** Better at capturing long-term dependencies and sequential context.
* **Conv1D Model:** Faster computation using filters applied across token sequences.

### 🧠 The Embedding Layer

The embedding layer maps integer token IDs into dense vectors, enabling the model to learn semantic relationships:

> Example: "apple" is closer to "fruit" than "car" in vector space.

### 🎲 Sampling Strategies

We implemented **temperature sampling** to improve text diversity:

* Avoids repetitive outputs
* Introduces controlled randomness
* More creative than simple argmax selection

---

## ⚠️ Phase 3: Understanding Hallucinations

A key focus of our research was understanding why LLMs sometimes generate incorrect but confident answers.

### ❗ Cause

LLMs are statistical models that predict the most likely sequence of words rather than verifying factual correctness.

### 🛡 Mitigation

* Encouraging **step-by-step reasoning**
* Providing more tokens for the model to "think"
* Structuring prompts to guide logical output

---

## 📈 Results & Evaluation

* Trained using **sparse categorical cross-entropy**
* Achieved measurable validation accuracy during training

### 🔍 Observations

* Base models often struggle with direct instructions
* They behave more like **text continuation systems**

### 🤖 Model Types

* **Base Model:** "Document simulator" (continues text)
* **Assistant Model:** "Helpful agent" (aligned using RLHF)

---

## 🔗 Project Resources

* 📓 Custom Training Notebook: *(https://drive.google.com/drive/folders/1gticFJ6B-3_ExfVWdgGh3TpI30eTKyV3?usp=sharing)*
* 📓 Model Investigation Notebook: *(https://colab.research.google.com/drive/181CrfZPazu_y1ABeAALD4wk1kYIEGqUs?usp=sharing)*
* PowerPoint Presentation: *(https://unioulu-my.sharepoint.com/:p:/g/personal/t3raan02_students_oamk_fi/IQAxNqCqMyX7RolJaevIvG2LAdAZSPPYrQjYccxLMKzzXdc?e=UaYx9x)*

---

## 📝 Key Terms Summary

| Term                | Definition                                                       |
| ------------------- | ---------------------------------------------------------------- |
| **Sequence Length** | Number of tokens the model can process at once (working memory). |
| **Tokenization**    | Breaking text into tokens for processing.                        |
| **Inference**       | Using a trained model to generate predictions.                   |
| **Hallucination**   | When a model generates plausible but incorrect information.      |

---

## 🚀 Conclusion

This project provided hands-on experience with LLM development, from preprocessing raw data to analyzing model behavior. By comparing architectures and exploring inference strategies, we gained practical insights into how modern language models function and their limitations.