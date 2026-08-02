# Gen AI Chatbot A/B Testing & Sentiment Analytics

An analytical project focused on comparing two Gen AI chatbot model variants (Model A vs Model B) across performance metrics like response latency, user satisfaction (thumbs up/down), and conversion rates. Built as part of the Global Certification Course (GCC) - Gen AI Track.

## 📌 Project Overview
This project sets up an in-memory SQL database (`abtestlogs`) in Google Colab to track and evaluate user interaction logs across different prompt categories (`Coding`, `Creative Writing`, `QA`, `Summarization`).

## 📊 Key Findings & Insights
- **Overall Winner:** Model B outperformed Model A across all key performance indicators.
- **Latency Advantage:** Model B was ~56.8% faster (908 ms avg latency) compared to Model A (2100 ms avg latency).
- **User Satisfaction & Conversion:** Model B achieved a 100% satisfaction rate and an 80% conversion rate, whereas Model A scored 40% in both metrics due to high latency delays in Creative Writing and Summarization tasks.

## 🛠 Tech Stack
- **Language:** Python
- **Database:** SQLite
- **Data Manipulation:** Pandas
- **Visualization:** Matplotlib
- **Environment:** Google Colab

## 🚀 How to Run
1. Open `GenAI_Chatbot_AB_Testing_and_Sentiment_Analytics.ipynb` in Google Colab.
2. Run all cells sequentially (`Ctrl + F9`).
3. View the generated SQL query tables and conversion rate comparison chart.
