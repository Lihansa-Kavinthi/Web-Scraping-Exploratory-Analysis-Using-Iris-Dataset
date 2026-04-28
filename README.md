# 🌸 Iris Data: Web Scraping & Exploratory Analysis

An automated data pipeline that scrapes the UCI Machine Learning Repository's Iris dataset, processes it into a structured format, and provides basic statistical insights.

---

## 🚀 Interactive Quick Start

You can run this project directly in your browser without installing anything locally:

* **Open in Google Colab**: Click the "Open in Colab" badge below to launch the notebook.
* **Run All Cells**: Navigate to `Runtime` > `Run all` to execute the scraper and see the data distribution.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME/blob/main/webscraping.ipynb)

---

## 🛠️ How It Works

The workflow is divided into two main stages:

### 1. The Scraper
Using the `requests` library, the script hits the UCI raw data endpoint. Since the source is a raw text file, the script:
* Splits the incoming text by line breaks.
* Parses comma-separated values (CSV) into a list format.
* Constructs a **Pandas DataFrame** with the following schema:

| Feature | Type | Description |
| :--- | :--- | :--- |
| **sepal_length** | Numeric | Length of the sepal in cm |
| **sepal_width** | Numeric | Width of the sepal in cm |
| **petal_length** | Numeric | Length of the petal in cm |
| **petal_width** | Numeric | Width of the petal in cm |
| **species** | Categorical | Target class (Setosa, Versicolor, Virginica) |

### 2. Data Export & Inspection
* The processed data is saved to `iris.csv` for local persistence.
* The script automatically prints the first 5 rows and a count of each species to verify data integrity.

---

## 📦 Dependencies
To run this locally, you will need:
* `pandas`
* `requests`
* `beautifulsoup4`

```bash
pip install pandas requests beautifulsoup4
```
### 💡 Pro-Tip for the Colab Badge:
In the code block above, look for `YOUR_GITHUB_USERNAME` and `YOUR_REPO_NAME`. Replace those with your actual GitHub username and the name of your repository so the "Open in Colab" button works perfectly!
