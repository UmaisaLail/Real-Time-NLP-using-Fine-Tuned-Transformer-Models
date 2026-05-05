## 📘 Project Overview

This project explores the fine-tuning of three major **Transformer architectures** — **Encoder-only, Decoder-only, and Encoder–Decoder models** — across different real-world Natural Language Processing tasks.

Each architecture is applied to a distinct problem to demonstrate its strengths and limitations:

- Sentiment analysis using **BERT**
- Code generation using **GPT-2**
- Text summarization using **T5 / BART**

In addition, an interactive **Streamlit/Gradio web application** was developed to test all models in real time and compare their outputs side-by-side.

---

## 🧩 Implemented Transformer Architectures

---

### 🔹 1. Encoder-Only Model: BERT — Sentiment Classification

**Task:** Classify customer feedback into sentiment categories (*positive, negative, neutral*).

**Dataset:**  
https://www.kaggle.com/datasets/vishweshsalodkar/customer-feedback-dataset?select=sentiment-analysis.csv

**Methodology:**

- Text preprocessing and cleaning of customer reviews
- Tokenization using **Hugging Face BERT tokenizer**
- Fine-tuning **BERT-base** for multi-class classification
- Model trained to learn contextual relationships in text

**Evaluation Metrics:**

- Accuracy
- F1-score
- Confusion Matrix analysis

**Outputs:**

- Trained sentiment classification model
- Evaluation reports and metrics
- Sample predictions on unseen reviews

---

### 🔹 2. Decoder-Only Model: GPT-2 — Pseudo-code to Python Code Generation

**Task:** Convert structured pseudo-code into executable Python code.

**Dataset:**  
https://github.com/sumith1896/spoc  
Reference Paper: https://arxiv.org/pdf/1906.04908

**Methodology:**

- Dataset preparation of pseudo-code and corresponding Python solutions
- Fine-tuning **GPT-2 (causal language model)**
- Model learns sequential code generation patterns
- Focus on syntax correctness and logical structure

**Evaluation Metrics:**

- BLEU Score
- CodeBLEU Score
- Human evaluation for readability and correctness

**Outputs:**

- Fine-tuned GPT-2 code generation model
- Preprocessing pipeline
- Interactive Gradio demo for live code generation

---

### 🔹 3. Encoder–Decoder Model: T5 / BART — Text Summarization

**Task:** Generate short, meaningful summaries from long-form articles.

**Dataset:**  
https://www.kaggle.com/datasets/gowrishankarp/newspaper-text-summarization-cnn-dailymail

**Methodology:**

- Cleaning and preprocessing article–summary pairs
- Fine-tuning **T5-base** and **BART-large**
- Learning abstractive summarization (not extractive copying)
- Model trained to compress semantic meaning into shorter text

**Evaluation Metrics:**

- ROUGE-1
- ROUGE-2
- ROUGE-L

**Outputs:**

- Fine-tuned summarization models
- Comparison of generated vs reference summaries
- Evaluation results across ROUGE metrics

---

## ⚙️ Tools & Technologies

| Category        | Technologies Used                          |
|----------------|---------------------------------------------|
| Framework       | PyTorch, Hugging Face Transformers         |
| Data Handling   | Pandas, NumPy                              |
| Visualization   | Matplotlib, Seaborn                        |
| Deployment      | Streamlit, Gradio                          |
| Evaluation      | NLTK, Scikit-learn, ROUGE, BLEU, CodeBLEU  |

---

## 📊 Performance Overview

| Architecture              | Task                      | Evaluation Metric | Outcome |
|--------------------------|--------------------------|------------------|---------|
| **BERT (Encoder-only)**  | Sentiment Classification | Accuracy / F1    | Strong performance on structured text classification |
| **GPT-2 (Decoder-only)** | Code Generation          | BLEU / CodeBLEU  | Generated syntactically correct Python code |
| **T5/BART (Enc-Dec)**    | Text Summarization       | ROUGE Scores     | High-quality abstractive summaries |

---

## 💡 Key Learnings

- Encoder-only models are highly effective for classification tasks
- Decoder-only models excel in generative tasks like code synthesis
- Encoder–decoder models are best suited for sequence transformation tasks
- Task type strongly determines the optimal Transformer architecture
- Fine-tuning significantly improves pretrained model adaptability

---

## 🌐 Deployment

A lightweight **Streamlit/Gradio-based interface** was developed to enable real-time testing of all models.

The interface allows users to:

- Enter customer feedback for sentiment prediction
- Provide pseudo-code for Python code generation
- Input articles for automatic summarization

This makes the system interactive, practical, and easy to evaluate across all three NLP tasks.
