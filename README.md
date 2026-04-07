# 🧠 Code Review Sentiment Analyzer

### Turning Developer Conversations into Actionable Insights

---

## 🚀 Project Summary

Modern software teams rely heavily on code reviews—but communication quality often goes unmeasured.

This project leverages **Natural Language Processing (NLP)** to analyze GitHub pull request comments and classify them into:

* 🟢 Positive
* 🔴 Negative
* 🟡 Constructive

It transforms raw developer conversations into **meaningful insights**, helping teams improve collaboration, reduce toxicity, and maintain a healthy engineering culture.

---

## 🎯 Why This Project Matters

Poor communication in code reviews can lead to:

* Reduced developer productivity
* Increased conflict within teams
* Slower release cycles

This solution enables teams to:

* 📊 Track communication trends
* ⚠️ Identify negative behavior early
* 📈 Improve team dynamics using data

---

## 🧠 Core Capabilities

### 🔍 Sentiment Intelligence

* Multi-class classification of PR comments
* Context-aware tone detection (not just basic sentiment)

### 🤖 Transformer-Based Model

* Built using DistilBERT from HuggingFace
* Fine-tuned for developer communication patterns

### 📊 Insight Generation

* Sentiment distribution across comments
* Trend analysis over time
* Developer-level sentiment tracking

### 🔮 Real-Time Predictions

* Classify new comments instantly
* Can be extended to live GitHub workflows

---

## 🛠️ Tech Stack

* **Programming:** Python
* **NLP:** Transformers (DistilBERT)
* **ML:** Scikit-learn
* **Data:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Optional Deployment:** Streamlit / FastAPI

---

## ⚙️ How It Works

```text
GitHub Comments → Data Cleaning → Tokenization → Model Training → Sentiment Prediction → Insights & Visualization
```

---

## ▶️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/code-review-sentiment-analyzer.git
cd code-review-sentiment-analyzer
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Project
https://colab.research.google.com/drive/1nhA6mK2RvwDyaL_DMuKlcLCiPmy6BCst?usp=sharing

```

---

## 🔮 Example Predictions

| Comment                                | Predicted Tone |
| -------------------------------------- | -------------- |
| "Great work, just refactor this part." | Constructive   |
| "This is completely wrong. Fix it."    | Negative       |
| "Looks fine to me."                    | Positive       |

---

## 📊 Key Outputs

* ✔️ Classification Report (Precision, Recall, F1-score)
* ✔️ Confusion Matrix
* ✔️ Sentiment Distribution Visualization
* ✔️ Comment-Level Predictions

---

## 💡 Business Value

This project goes beyond ML by delivering **real-world impact**:

* Enhances engineering team collaboration
* Helps managers monitor communication health
* Detects toxic patterns early
* Supports data-driven team improvements

---

## 🔥 Future Scope

* 🌐 Live GitHub API integration
* 📊 Power BI / Tableau dashboard
* 🤖 AI-based comment rewriting (negative → constructive)
* 📩 Slack/Teams integration for alerts
* 🧠 Advanced sarcasm detection

---

## 🏆 Resume-Ready Highlight

Designed and developed an NLP-based sentiment analysis system using transformer models to classify developer code review comments into positive, negative, and constructive categories, enabling actionable insights into team communication and collaboration trends.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐

---
