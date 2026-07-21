# 🏦 AML Transaction Monitoring — Python Analysis

A Python project simulating a real **Anti-Money Laundering (AML) 
transaction monitoring system** using pandas, matplotlib, and seaborn.

---

## 🚨 AML Typologies Detected
| Pattern | Description |
|---|---|
| **Structuring** | Multiple CASH transactions just under €10,000 threshold |
| **Fan-Out** | One customer sending to many counterparties same day |
| **Volume Spike** | Transaction far exceeding declared profile to high-risk country |
| **Round-Tripping** | Money sent out and returned within 7 days |

---

## 🛠️ Tech Stack
- Python, pandas, numpy, matplotlib, seaborn, openpyxl

## 🚀 How to Run
1. Clone the repo
2. Create virtual environment: `python -m venv .venv`
3. Activate: `source .venv/Scripts/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Open `scripts/aml_analysis.ipynb`

---

## ⚠️ Disclaimer
All data is entirely synthetic — for learning purposes only.

---
*Built for self-directed learning in Python and AML compliance analytics.*