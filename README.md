# 🎬 CineTelugu — Telugu Movie Recommendation Engine

A full-stack ML-powered movie recommendation system built with Python & Streamlit,
featuring content-based filtering using TF-IDF vectorization and cosine similarity.

---

## 🚀 Quick Start (VS Code)

### Step 1 — Prerequisites
Make sure you have **Python 3.8+** installed.
```
python --version
```

### Step 2 — Open in VS Code
```
cd telugu_movie_recommender
code .
```

### Step 3 — Create Virtual Environment (recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Mac / Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 4 — Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 5 — Run the App
```bash
streamlit run app.py
```

The app will open automatically at: **http://localhost:8501**

---

## 🔐 Authentication

- **Sign Up** with any username, email & password (min 6 chars)
- **Log In** with your credentials
- User data is stored locally in `users.json`
- Each user has their own **Watchlist**
- Sessions persist across app refreshes

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔐 Auth | Full Sign Up / Log In / Logout with validation |
| 🔍 Search | Search by title, director, cast, genre, tags |
| 🎯 Recommendations | TF-IDF + Cosine Similarity (ML-powered) |
| 🖼️ Posters | Movie posters via OMDb API with fallback |
| 🔖 Watchlist | Personal watchlist per user |
| 🎨 Filters | Genre, Language, Year range, Sort |
| 📊 Stats | Dashboard with movie statistics |

---

## 🤖 ML Details

**Algorithm:** Content-Based Filtering
**Vectorizer:** TF-IDF (Term Frequency–Inverse Document Frequency)
**Features Used:**
- Genre (Action, Drama, Romance, etc.)
- Director name
- Cast members
- Tags (epic, romantic, thriller, etc.)
- Language (Telugu / Telugu Dubbed)

**Similarity:** Cosine Similarity between TF-IDF feature vectors
**Output:** Top 6 most similar movies with match percentage

---

## 📁 Project Structure

```
telugu_movie_recommender/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── users.json          # Auto-created on first signup
└── README.md           # This file
```

---

## 🎬 Movie Database

- **50+ Telugu movies** from 2000–2024
- Includes original Telugu films AND Telugu dubbed movies
- Covers genres: Action, Drama, Romance, Thriller, Comedy, Fantasy, Sci-Fi, Historical, Sports, Biography, Legal

**Sample Movies:**
- Baahubali Series, RRR, Magadheera (S.S. Rajamouli)
- Arjun Reddy, Geetha Govindam (Vijay Deverakonda)
- Pushpa 1 & 2, Ala Vaikunthapurramuloo (Allu Arjun)
- Jersey, Sita Ramam, HanuMan, Kalki 2898 AD
- KGF 1 & 2, Vikram, Drishyam 2, Animal (Dubbed)

---

## 🖼️ Movie Posters (Optional Enhancement)

To get real movie posters:
1. Register for a **free API key** at [omdbapi.com](http://www.omdbapi.com/apikey.aspx)
2. In `app.py`, find the `fetch_poster()` function
3. Replace `api_key = "trilogy"` with your actual key

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Core language |
| Streamlit | Web UI framework |
| Pandas | Data manipulation |
| NumPy | Numerical computing |
| Scikit-Learn | TF-IDF + Cosine Similarity |
| Requests | Poster API calls |
| Pillow | Image processing |

---

## 💡 Troubleshooting

**Port already in use:**
```bash
streamlit run app.py --server.port 8502
```

**Module not found:**
```bash
pip install -r requirements.txt --upgrade
```

**Poster images not loading:**
- App uses placeholder images as fallback — this is normal without an OMDb API key.

---
** SCREENSHOTS OF THE APPLICATION **
<img width="1247" height="975" alt="image" src="https://github.com/user-attachments/assets/f06e4055-2e45-4701-980a-c89b27d562bd" />
<img width="1111" height="957" alt="image" src="https://github.com/user-attachments/assets/93756086-d8a9-46ee-9e5b-05f44dfce8f1" />
<img width="1172" height="911" alt="image" src="https://github.com/user-attachments/assets/11fdc21f-955c-4855-86c7-3115c4b395fa" />
<img width="1170" height="927" alt="image" src="https://github.com/user-attachments/assets/d41763a6-cb8f-4b1f-b1e3-717a08bb637c" />
<img width="1187" height="962" alt="image" src="https://github.com/user-attachments/assets/30cc345b-c606-4bc3-a525-4ec81d1e63a7" />







Made with ❤️ for Telugu Cinema | 2000–2024
