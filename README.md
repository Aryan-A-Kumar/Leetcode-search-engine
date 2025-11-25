# Search Engine for DSA Questions

A simple full-stack project to help users quickly discover relevant DSA problems. I scraped questions from **LeetCode** and built a lightweight search engine using **TF-IDF** for ranking, along with a clean React frontend and a Node.js backend.

---

##  What It Does
- Scrapes DSA questions using **Selenium** and **BeautifulSoup**
- Lets you search using natural language queries
- Returns the **top 20 most relevant** questions
- Shows results in a simple, fast **React.js UI**
- Uses a **Node.js/Express** backend to compute TF-IDF scores

---

## How It Works
1. **Scraper:** Collects question titles, tags, difficulty, and descriptions from LeetCode.  
2. **Vectorizer:** Converts all problems into TF-IDF vectors.  
3. **Search API:** Computes cosine similarity with the user query.  
4. **Frontend:** Displays ranked results instantly.

---

## Tech Stack
- **Frontend:** React.js  
- **Backend:** Node.js + Express  
- **Scraper:** Python, Selenium, BeautifulSoup  
- **Search:** TF-IDF + cosine similarity  

---

## Getting Started

```bash
# 1. Run the scraper
cd scraper
python3 scrape.py

# 2. Start backend
cd backend
npm install
node index.js

# 3. Start frontend
cd frontend
npm install
npm run dev
