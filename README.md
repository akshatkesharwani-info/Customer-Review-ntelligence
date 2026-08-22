Customer Review Intelligence System
 
![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Free APIs](https://img.shields.io/badge/AI%20cost-%240%20(free%20tier)-success)

Problem: Companies get flooded with customer reviews and don't have time to read through thousands of them manually. This project turns raw review text into a short, readable summary.

What it does:

Scores sentiment (Positive / Negative / Neutral) on every review using VADER
Runs topic modelling (LDA) specifically on the negative reviews to surface the actual recurring complaint themes — not just "negative," but what is negative
AI combines the sentiment stats + topics into a short executive summary

What it outputs:

A sentiment breakdown (pie chart)
5 topic clusters extracted from negative reviews (e.g. delivery delays, packaging issues, customer support problems)
A 2-3 sentence AI-written summary of what customers like and what's driving dissatisfaction

Key learning: topic modelling works far better when run only on negative reviews — modelling all reviews together just surfaces generic, unhelpful themes.

Dataset: Amazon product reviews (Datafiniti Consumer Reviews dataset)
Tech: Python, NLTK (VADER sentiment), scikit-learn (TF-IDF + LDA), Cerebras/Groq API
