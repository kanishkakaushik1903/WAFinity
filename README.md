## 🛡️ WAFinity - Hybrid Web Application Firewall

![WAF Status](https://img.shields.io/badge/Status-Active-success)
![Python Version](https://img.shields.io/badge/Python-3.8+-blue)
![Framework](https://img.shields.io/badge/Framework-Flask-lightgrey)
![ML Model](https://img.shields.io/badge/AI-Machine%20Learning-orange)

**WAFinity** is a lightweight, hybrid Web Application Firewall designed to protect web applications from cyber threats. It employs a two-tier detection strategy:
1. **Signature-Based Detection**: Instantly identifies known attack patterns (SQL Injection, XSS).
2. **Anomaly-Based Detection (ML)**: Uses Machine Learning to analyze request features (Entropy, Length, Character ratios) for zero-day or obfuscated threats.

---

## 🚀 Features
* **Hybrid Detection Engine**: Combines regex pattern matching with ML prediction.
* **Real-Time Validation**: Users can test requests via a responsive web dashboard.
* **Modular Architecture**: Built with Flask Blueprints for scalable routing.
* **Feature Extraction**: Analyzes URI, GET, and POST data for entropy and structural anomalies.
* **Logging**: Detailed audit logs of all detection events in `logs/detections.log`.

---
<img width="1849" height="865" alt="image" src="https://github.com/user-attachments/assets/69084877-f2ff-4012-8c8c-524e44017d00" />
<img width="1875" height="622" alt="image" src="https://github.com/user-attachments/assets/de488c0b-e572-4fba-acb7-75be837d61f7" />
<img width="1875" height="622" alt="image" src="https://github.com/user-attachments/assets/6f4f4bbe-6b78-43a6-86cb-226ab0f69d03" />
<img width="1745" height="863" alt="image" src="https://github.com/user-attachments/assets/dbb84a55-7d53-4688-8186-114795024030" />



## 📂 Project Structure

```text
WAFinity/
│── app.py                  # Application Entry Point
│── requirements.txt        # Python Dependencies
│── README.md               # Documentation
│
├── logs/
│   └── detections.log      # Audit logs for detection results
│
├── src/
│   └── hybrid_waf/
│       ├── models/
│       │   └── ml_model.pkl    # Pre-trained Machine Learning Model
│       ├── routes/
│       │   ├── main.py         # UI Routes (Landing & Home)
│       │   └── proxy.py        # API Routes (Request Checking Logic)
│       └── utils/
│           ├── signature_checker.py  # Regex-based Pattern Matching
│           ├── preprocessor.py       # Feature Engineering Logic
│           └── ml_checker.py         # ML Model Loader & Predictor
│
├── templates/
│   ├── index.html              # Landing Page
│   └── home.html               # Request Checker Dashboard
│
└── static/
    ├── styles.css              # Global Styling
    └── home.js                 # Frontend Logic (AJAX/Fetch)
