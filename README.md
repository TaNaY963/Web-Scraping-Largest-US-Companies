# Web-Scraping-Largest-US-Companies
# 🕸️ Web Scraping: Largest Companies in the United States by Revenue

This project demonstrates how to perform web scraping using **Python**, **BeautifulSoup**, and **Pandas** to extract structured data from Wikipedia.

The notebook scrapes the **List of largest companies in the United States by revenue**, extracts the company table, cleans the data, and stores it in a Pandas DataFrame for further analysis.

---

## 📌 Project Overview

The project performs the following tasks:

- Sends an HTTP request to the webpage
- Parses HTML using BeautifulSoup
- Locates the target table
- Extracts table headers
- Extracts all company records
- Stores the scraped data into a Pandas DataFrame
- Displays the cleaned dataset

---

## 📊 Dataset

Source:

https://en.wikipedia.org/wiki/List_of_largest_companies_in_the_United_States_by_revenue

The extracted table includes information such as:

- Rank
- Company Name
- Industry
- Revenue (USD Millions)
- Revenue Growth
- Employees
- Headquarters

---

## 🛠 Technologies Used

- Python
- Requests
- BeautifulSoup4
- Pandas
- Jupyter Notebook

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Web-Scraping-Largest-US-Companies.git
```

Move into the project folder

```bash
cd Web-Scraping-Largest-US-Companies
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
WebScraping.ipynb
```

---

## 📷 Output

Example output:

| Rank | Name | Industry | Revenue |
|------|------|----------|---------|
| 1 | Walmart | Retail | 680,985 |
| 2 | Amazon | Retail & Cloud Computing | 637,959 |
| ... | ... | ... | ... |

---

## 📚 Learning Objectives

This project demonstrates:

- HTML parsing
- Web scraping using BeautifulSoup
- Working with HTML tables
- Data extraction
- Data cleaning using Pandas
- Creating DataFrames from scraped data

---

## 📁 Repository Structure

```
Web-Scraping-Largest-US-Companies
│
├── WebScraping.ipynb
├── README.md
├── requirements.txt
├── output.csv
└── output.png
```

---

## ⚠ Disclaimer

This project is created for educational purposes only.

The data belongs to its original owners and is publicly available on Wikipedia.

---

## 👨‍💻 Author

**Tanay Pant**

GitHub: https://github.com/TaNaY963

LinkedIn: *(Add your LinkedIn profile here)*
