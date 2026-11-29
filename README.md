# Sentiment-Analysis-of-Hospital-Patient-Reviews-using-LLM
LLM-based sentiment analysis of hospital patient reviews with aspect-level insights

## Problem Statement

Using the **hospital dataset**, build a sentiment analysis system for hospital patient reviews.

Sentiment labels may include **Positive**, **Negative**, and **Neutral**.

### Requirements:
- You must use a **Large Language Model (LLM)**.
- In addition to sentiment classification, extract meaningful insights from the reviews.  
  These insights may include patterns at different levels, such as frequently occurring keywords and higher-level themes or topics.

---

## Dataset

The dataset (`hospital.csv`) contains patient reviews with the following columns:
- `Feedback`: The review text
- `Sentiment Label`: Binary label (0 = Negative, 1 = Positive)
- `Ratings`: Star rating from 1 to 5


---

## Solution Overview

In this project, I used **Gemini** as the Large Language Model to:

1. Classify the overall sentiment of each review (Positive / Negative / Neutral)
2. Detect mixed reviews (reviews that contain both praise and criticism)
3. Extract aspects/themes mentioned in the reviews (e.g., Doctors, Nursing & Staff, Billing & Cost, Waiting Time, etc.) along with the sentiment toward each aspect
4. Extract supporting evidence (short quotes) from the review text
5. Perform keyword analysis and generate insights

---

## Project Structure
├── data/

│   └── hospital.csv              

├── Task1_Sentiment.ipynb         

└── requirements.txt
