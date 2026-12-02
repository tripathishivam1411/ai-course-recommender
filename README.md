# 🎓 AI Course Recommendation System

An intelligent course recommendation system that helps learners discover relevant courses based on their interests and learning preferences.

Built using **Python, Flask, Machine Learning, TF-IDF Vectorization, and Cosine Similarity**, this project demonstrates how Natural Language Processing (NLP) techniques can be used to create personalized course recommendations.

## 🚀 Features

- 🔍 **Interest-Based Recommendations:** Find relevant courses based on user interests and preferred topics.
- 🤖 **AI-Powered Matching:** Uses TF-IDF vectorization to process course information.
- 📊 **Similarity Scoring:** Applies Cosine Similarity to identify courses matching user preferences.
- 🎯 **Personalized Results:** Ranks available courses according to their relevance to the user's input.
- 🌐 **Web Interface:** Provides an interactive interface built using Flask.
- 📚 **Course Dataset:** Uses a structured dataset containing course information.

## 🧠 How It Works

The recommendation engine uses a content-based filtering approach.

### 1. User Input

Users enter their interests, preferred subjects, or topics they want to learn.

### 2. Text Processing

The input and course information are processed to prepare textual data for feature extraction.

### 3. TF-IDF Vectorization

TF-IDF (Term Frequency–Inverse Document Frequency) converts textual information into numerical vectors.

It identifies important words in course descriptions while reducing the importance of commonly occurring words.

### 4. Cosine Similarity

Cosine Similarity measures the similarity between the user's interests and course information.

The similarity scores help identify the most relevant courses.

### 5. Course Recommendation

Courses are ranked based on their similarity scores, and the most relevant results are presented to the user.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Flask | Web application framework |
| Scikit-learn | Machine learning and text vectorization |
| TF-IDF | Text feature extraction |
| Cosine Similarity | Similarity calculation |
| Pandas | Dataset processing |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |

## 📂 Project Structure

```text
ai-course-recommender/
│
├── app.py                 # Main application (if applicable)
├── requirements.txt       # Python dependencies
├── dataset/               # Course dataset
├── templates/             # HTML templates
├── static/                # CSS, JavaScript and assets
└── README.md              # Project documentation
```

*Note: Adjust the structure above to match the actual repository files.*

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.9 or later
- pip
- Git

### 1. Clone the repository

```bash
git clone https://github.com/tripathishivam1411/ai-course-recommender.git
```

### 2. Navigate to the project directory

```bash
cd ai-course-recommender
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

*Use the actual application entry point and dependency filename from your repository if they differ.*

## 📈 Recommendation Algorithm

The system primarily demonstrates two important concepts:

**TF-IDF Vectorization**

Converts textual course descriptions and user interests into numerical representations.

**Cosine Similarity**

Calculates the similarity between vectors using:

\[
\text{Cosine Similarity}(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
\]

A higher similarity score indicates greater textual relevance between the user's interests and a course.

## 🔮 Future Improvements

- Add course filtering by difficulty level.
- Include ratings and course reviews.
- Improve recommendation accuracy.
- Add user profiles and saved courses.
- Introduce personalized learning paths.
- Integrate additional course datasets.
- Improve the user interface and mobile responsiveness.

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Natural Language Processing (NLP).
- Content-Based Recommendation Systems.
- TF-IDF Feature Extraction.
- Cosine Similarity.
- Python Web Development.
- Dataset Processing.
- Machine Learning Fundamentals.

## 👨‍💻 Author

**Shivam Tripathi**

B.Tech – Computer Science and Engineering

GitHub: [tripathishivam1411](https://github.com/tripathishivam1411)

LinkedIn: [Shivam Tripathi](https://www.linkedin.com/in/shivam-tripathi-442096308/)

Project Repository: [AI Course Recommendation System](https://github.com/tripathishivam1411/ai-course-recommender)

---

⭐ If you find this project useful, consider giving it a star on GitHub!

*Built with Python and Machine Learning to make course discovery smarter.*
