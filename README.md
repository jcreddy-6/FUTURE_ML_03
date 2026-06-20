# 📄 Resume / Candidate Screening System
### Future Interns — Machine Learning Internship | Task 3

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-purple)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Objective
Build an ML system to automatically screen and rank resumes
based on a given job role, extract skills, identify skill gaps,
and rank candidates based on their role fit.

---

## 📂 Dataset
- **Source:** [Kaggle - Resume Dataset](https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset)
- **File:** Resume.csv

---

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| Python 3.10+ | Core language |
| Pandas | Data manipulation |
| NLTK | Text preprocessing |
| Scikit-learn | TF-IDF, Cosine Similarity & ML models |
| Matplotlib / Seaborn | Visualizations |

---

## 🔑 Key Features
- ✅ Resume text cleaning & parsing
- ✅ TF-IDF vectorization (5000 features)
- ✅ Skill extraction & matching with job descriptions
- ✅ Candidate ranking based on cosine similarity scores
- ✅ Skill gap identification per job role
- ✅ Match score heatmap visualization

---

## 📊 Models Used
| Model | Purpose |
|-------|---------|
| Logistic Regression | Resume category classification |
| Random Forest | Best performing classifier |
| Cosine Similarity | Resume-Job matching & ranking |

---

## 🎯 Job Roles Matched
| Role | Key Skills |
|------|-----------|
| Data Science | Python, ML, Pandas, NumPy, Statistics |
| Python Developer | Python, Django, Flask, REST API |
| Java Developer | Java, Spring, Hibernate, SQL |
| Web Designing | HTML, CSS, JavaScript, React |
| DevOps Engineer | Docker, Kubernetes, AWS, CI/CD |

---

## 📁 Project Structure
FUTURE_ML_03/
├── data/
│   └── Resume.csv
├── resume_screening.ipynb
├── requirements.txt
└── README.md
---

## 🚀 How to Run
1. Clone the repository
```bash
git clone https://github.com/jcreddy-6/FUTURE_ML_03.git
cd FUTURE_ML_03
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Open the notebook
```bash
code resume_screening.ipynb
```

4. Run all cells (`Ctrl + Shift + P` → Run All)

---

## 📈 Visualizations Generated
- Resume Distribution by Job Category
- Resume-Job Match Score Heatmap
- Skill Gap Analysis per Role

---

## 👤 Author
**Jhansi Chandra Reddy**
- GitHub: [@jcreddy-6](https://github.com/jcreddy-6)
- LinkedIn: [jhansi-chandra-reddy](https://www.linkedin.com/in/jhansi-chandra-reddy-a14b15382)
- Internship: Future Interns — Machine Learning Track

---

## 🏷️ Tags
`machine-learning` `nlp` `resume-screening` `cosine-similarity`
`tfidf` `scikit-learn` `nltk` `skill-gap` `future-interns`
