
# Spotify Lyric Search – Machine Learning Project

## Project Overview
Spotify Lyric Search is a Machine Learning and Natural Language Processing (NLP) project that identifies the **Song Title** and **Artist** from a small snippet of song lyrics.

The system uses a **similarity-based text identification approach** built on TF-IDF vectorization and cosine similarity, making it efficient and scalable for large lyric datasets (50k+ songs).

---

## Objective
To develop a text-identification algorithm that:
- Accepts a short lyrics snippet as input
- Analyzes textual similarity with known song lyrics
- Predicts the most relevant **Song Title** and **Artist**

---

## Problem Type
- Text Identification
- Information Retrieval / Similarity Search
- Natural Language Processing (NLP)

---

## Dataset
**Spotify 50k+ Songs Dataset**
 
---

##  Technology Stack
- **Programming Language:** Python  
- **Libraries Used:**  
  - pandas, numpy  
  - scikit-learn  
  - TensorFlow (optional / future extension)  
- **Environment:** Jupyter Notebook  
- **Version Control:** GitHub  

---

##  Project Workflow
Lyrics Snippet  
→ Text Preprocessing  
→ TF-IDF Vectorization  
→ Cosine Similarity  
→ Predicted Song Title & Artist  

---

##  Methodology

### 1️⃣ Text Preprocessing
- Convert text to lowercase
- Remove punctuation and special characters
- Tokenize text
- Remove English stopwords

(Implemented without NLTK to avoid runtime issues)

---

### 2️⃣ Feature Extraction
- TF-IDF (Term Frequency–Inverse Document Frequency) converts lyrics into numerical vectors.

---

### 3️⃣ Similarity-Based Model
- Cosine similarity compares the input lyrics with all dataset lyrics.
- The song with the highest similarity score is selected.

---

### 4️⃣ Model Evaluation
The model is evaluated using:
- **Top-1 Accuracy** – exact match
- **Top-5 Accuracy** – correct song appears in top 5 predictions

Top-5 accuracy is emphasized as it better represents real-world lyric search systems.

---

##  Sample Output
Input Lyrics:  
"hello from the other side I must have called a thousand times"

Predicted Song: Hello  
Predicted Artist: Adele  

---

## 📁 Project Structure
Spotify-Lyric-Search/  
├── data/  
│   └── spotify_songs.csv  
├── notebook/  
│   └── spotify_lyric_search.ipynb    
├── README.md  
└── requirements.txt  

---

##  How to Run the Project
1. Clone the repository  
2. Install dependencies  
3. Run the Jupyter Notebook  
4. Execute all cells  

---

##  Instruction Compliance
- Text preprocessing implemented  
- Similarity-based ML model used  
- Song title and artist predicted from lyrics  
- Python-based implementation  
- Accuracy evaluation included  

---

##  Future Enhancements
- Transformer-based models (BERT)
- Faster similarity search using FAISS
- TensorFlow-based deep learning classifier
- Web interface using Flask or Streamlit

---

##  Conclusion
This project demonstrates an efficient and scalable approach to lyric-based song identification using NLP and Machine Learning techniques without heavy training requirements.

---

##  Author
Partha Gayen
"""

