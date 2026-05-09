# 📊 YouTube Data Analysis

This project demonstrates how to extract, analyze, and process YouTube video data using the **YouTube Data API v3**. It collects real-time statistics such as views, likes, comments, and metadata for multiple videos and performs analysis using Python.

The project is implemented in **Google Colab** and uses **Pandas** for data handling and analysis.

---

## 🚀 Features

- 🔑 Fetch data using YouTube Data API v3  
- 📺 Extract video details:
  - Title  
  - Views  
  - Likes  
  - Comments  
  - Channel Name  
  - Published Date  
- 🧹 Data cleaning and preprocessing  
- 📊 Structured data storage using Pandas DataFrame  
- 📈 Basic data analysis for insights  

---

## 🛠️ Tech Stack

- **Python**
- **Google Colab**
- **YouTube Data API v3**
- **Pandas**

---

## 📂 Project Structure
```text
YouTube-Data-Analysis/
│
├── YouTube Data Analysis Using YouTube API.ipynb
├── README.md
```

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/youtube-data-analysis.git
cd youtube-data-analysis

### 2. Get YouTube API Key
Go to Google Cloud Console
Enable YouTube Data API v3
Generate an API Key

### 3. Add API Key

⚠️ Important: Do NOT hardcode your API key in the notebook.

Instead, use:

import os
api_key = os.getenv("YOUTUBE_API_KEY")

Or store it in a .env file.

### 4. Run the Notebook

Open the notebook in Google Colab and run all cells.
