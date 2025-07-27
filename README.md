# 🧠 Abstractive Summarization of Health Articles using Pegasus

This project applies **transfer learning** on the `google/pegasus-pubmed` model to generate abstractive summaries of medical and health-related articles. The model is fine-tuned on a biomedical dataset to produce concise, meaningful summaries tailored for healthcare literature.

---

## 📌 Project Overview

- **Objective**: Generate abstractive summaries from health-related articles using a pretrained Transformer.
- **Model**: `google/pegasus-pubmed` – pre-trained on biomedical corpora (PubMed).
- **Approach**: Fine-tune the model using domain-specific summaries, evaluate with ROUGE metrics, and deploy as a simple summarization web tool.

---

## 🧠 Model Details

- **Architecture**: Pegasus (Transformer encoder-decoder)
- **Fine-Tuned Using**: Hugging Face’s `Trainer` API
- **Tokenizer**: SentencePiece tokenizer pre-trained with Pegasus
- **Training Environment**: Google Colab (GPU)

---

## 🔍 Dataset

- **Source**: [Kaggle – PubMed Summarization Dataset](https://www.kaggle.com/datasets/thedevastator/pubmed-article-summarization-dataset/data)
- **Structure**:
  - `article`: full-text medical or health article
  - `abstract`: human-written, domain-relevant abstract

---

## 📈 Evaluation

Used ROUGE metric to assess model performance on a test split.

| Metric      | Score     |
|-------------|-----------|
| ROUGE-1     | 45.5%     |
| ROUGE-2     | 19.8%     |
| ROUGE-L     | 28.7%     |

These results indicate strong performance in capturing key information and generating readable summaries.

---

## 🖥️ Web Deployment

A simple **Flask** app was created to allow real-time summarization:

- Input: Long biomedical article (plain text)
- Output: Generated summary
- Lightweight frontend with HTML/CSS

---

## 🧠 Future Improvements
- Integrate other Pegasus variants (e.g., pegasus-large)
- Support multi-document summarization
- Build advanced UI with summary editing and download
- Evaluate using human annotation and BLEU/BERTScore

---

## 👥 Team
- Davin Williem – Model Development & Web Integration
- Group 7 Members – Research, Dataset Preparation, Reporting
- Supervisors:
  - Juni Nurma Sari, S.Kom., M.MT
  - Ahmad Ali Munawar, S.Tr. Kom

---

## 📜 License
This project is for academic and research purposes only. All rights reserved by the original dataset providers and authors.
