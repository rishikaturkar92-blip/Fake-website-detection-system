# PhishGuard AI — Fake Website Detection System

A machine-learning-based web application that analyzes website URLs and estimates whether they may be legitimate, suspicious, or phishing-related.

The project extracts lexical features from URLs, uses a trained classification model to estimate risk, and displays explainable warning signs. Optional live domain checks can inspect WHOIS registration age and HTTPS certificate validity.

> **Important:** This is an educational project and a risk-assessment aid. It cannot guarantee that a website is safe or malicious. Do not enter passwords, payment details, or other sensitive information on a site based only on this tool's result.

## Features

- URL-based feature extraction (length, host, subdomains, digits, special characters, suspicious keywords, and more).
- Machine learning model training and comparison.
- Risk score and verdict: `LIKELY SAFE`, `SUSPICIOUS`, or `FAKE / PHISHING`.
- Explainable red flags to help users understand the result.
- Optional live domain checks (WHOIS age and SSL certificate validity).
- Streamlit dashboard for scanning URLs and viewing model metrics.

## Project structure

```text
fake-website-detector/
├── app.py
├── requirements.txt
├── README.md
├── data/
│   └── urls.csv
├── models/
│   ├── best_model.joblib
│   └── metrics.json
└── src/
    ├── features.py
    ├── make_sample_data.py
    ├── predict.py
    └── train.py
```

## Requirements

- Python 3.9 or later
- pip

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/fake-website-detector.git
   cd fake-website-detector
   ```

2. (Recommended) Create and activate a virtual environment:

   **Windows**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

   **macOS / Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Run the application

From the project root directory:

```bash
streamlit run app.py
```

Open the local URL shown in the terminal by Streamlit, then enter a website URL to scan it.

## Train the model

The repository includes a small synthetic demonstration dataset. To recreate it and train the model:

```bash
python src/make_sample_data.py
python src/train.py
```

Training compares the available classifiers (Logistic Regression, Random Forest, Gradient Boosting, and XGBoost when installed) and saves the best-performing model to `models/best_model.joblib`. Evaluation metrics are written to `models/metrics.json`.

The application expects the commands to be run from the repository root.

## Use a real dataset

For meaningful evaluation, replace `data/urls.csv` with a properly labelled dataset containing these columns:

| Column | Description |
|---|---|
| `url` | Website URL |
| `label` | `1` for phishing/fake, `0` for legitimate |

Use datasets from reputable sources and check their terms of use before redistribution. Keep training and test data separate, and evaluate the model on representative, previously unseen URLs.

**Dataset note:** The included sample-data generator creates synthetic examples for demonstration. Metrics produced from that synthetic dataset are not evidence of real-world phishing-detection accuracy. The model may not generalize to real websites.

## Optional live checks

In the Streamlit interface, enable **Run live domain checks** to attempt WHOIS domain-age and SSL certificate checks. This option requires an internet connection. Some domains may not return WHOIS information, and network or certificate checks may fail; missing results should not be interpreted as proof that a website is safe.

## Technologies used

- Python
- pandas and NumPy
- scikit-learn
- XGBoost (optional)
- joblib
- Streamlit
- Requests and BeautifulSoup
- python-whois
- tldextract

## Limitations

- URL patterns alone cannot reliably identify every phishing website.
- A legitimate website may have suspicious-looking URL features, and a phishing website may look normal.
- WHOIS and SSL checks are optional and may be unavailable or incomplete.
- Risk scores are model estimates, not guarantees or security certifications.
- Always verify a website's domain independently and use trusted sources before sharing sensitive information.

## Disclaimer

This project is developed for educational and demonstration purposes. The authors are not responsible for decisions made solely on the basis of its predictions.

## License

No license has been specified yet. Add a license file before allowing others to reuse, modify, or distribute this project.
