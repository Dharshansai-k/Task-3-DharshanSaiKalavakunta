# 🤖 AI Recommendation System using TF-IDF and Cosine Similarity

## 📌 Overview

This project was developed as part of the **Artificial Intelligence Internship at Decode Labs**.

The goal is to build a recommendation system that suggests suitable technology career paths based on a user's skills and interests. The system uses **TF-IDF Vectorization** and **Cosine Similarity** to find the most relevant career recommendations.

---

## 🎯 Objective

* Accept user skills as input.
* Convert skills into numerical representations using TF-IDF.
* Calculate similarity between user skills and predefined job-role skill sets.
* Recommend the Top 3 most suitable career paths.

---

## 🛠 Technologies Used

* Python
* Pandas
* Scikit-Learn

  * TfidfVectorizer
  * Cosine Similarity

---

## 📂 Dataset

The system contains predefined technology roles and their required skills:

* Data Scientist
* Machine Learning Engineer
* AI Engineer
* Data Analyst
* Backend Developer
* DevOps Engineer
* Cloud Engineer

---

## 🔄 Workflow

### 1. User Input

The user enters skills such as:

```text
Python, Machine Learning, SQL
```

### 2. TF-IDF Vectorization

Converts textual skills into numerical feature vectors.

### 3. Cosine Similarity

Measures similarity between user skills and job-role skill sets.

### 4. Ranking

Roles are ranked according to similarity scores.

### 5. Recommendation

The system displays the Top 3 matching career recommendations.

---

## 📊 Example Output

```text
Top 3 Recommendations

Data Scientist --> Match Score: 82.34%
AI Engineer --> Match Score: 74.52%
Machine Learning Engineer --> Match Score: 71.18%
```

---

## 🚀 Features

* Interactive user input
* Career recommendation engine
* TF-IDF based text vectorization
* Cosine Similarity scoring
* Top 3 recommendation ranking
* Easy to extend with additional roles and skills

---

## 📁 Project Structure

```text
Decodelabs_Project3/
│
├── Project3.ipynb
├── README.md
└── screenshots/
    ├── input.jpeg
    ├── recommendations.jpeg
    └── output.jpeg
```

---

## 📈 Concepts Learned

* Recommendation Systems
* Natural Language Processing (NLP)
* TF-IDF Vectorization
* Cosine Similarity
* Information Retrieval
* Pattern Matching

---

## 🎓 Learning Outcome

Through this project, I learned how recommendation systems work by transforming textual skill data into numerical vectors and identifying similar career paths using cosine similarity.

---

## 👨‍💻 Author

**Dharshan Sai Kalavakunta**

Artificial Intelligence Intern
Decode Labs

---

## 📜 Internship Project

Project 3 – AI Recommendation Logic
Decode Labs Artificial Intelligence Internship Program
