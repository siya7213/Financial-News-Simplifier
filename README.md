# theCFO – AI-Powered Financial Intelligence Dashboard

### NASSCOM AI Specialist – BFSI Project

## Project Overview

**theCFO** is a financial intelligence dashboard designed to simplify financial data analysis and help businesses make informed financial decisions.

The application provides a centralized interface for monitoring financial performance, analyzing cash flow, identifying financial variances, simplifying financial news, and supporting business decision-making.

## Key Features

- **Executive Cockpit:** Displays key financial performance indicators and business metrics.
- **Cash Flow Runway Analysis:** Provides cash flow monitoring and forecasting.
- **Intelligence & Variances:** Helps identify financial discrepancies and unusual patterns.
- **Financial News Simplifier:** Converts complex financial news into simplified summaries and actionable CFO-oriented insights.
- **Manual Document Upload:** Supports uploading invoice, ledger, and bank statement data.
- **Action Execution Center:** Provides a centralized interface for reviewing suggested financial actions.

## Technology Stack

- Python
- Streamlit
- Pandas
- NumPy
- Plotly
- spaCy
- Regular Expressions (Regex)

## Project Structure

```text
theCFO/
│
├── app.py
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
│
├── assets/
│   └── screenshots/
│
├── sample_data/
│   ├── sample_invoices.csv
│   ├── sample_ledger.csv
│   └── sample_bank_statement.csv
│
└── documentation/
    └── theCFO_Documentation.pdf
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### 2. Navigate to the Project Directory

```bash
cd theCFO
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using `.env.example` as a template.

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Usage

1. Launch the application.
2. Navigate through the available dashboard sections.
3. Upload financial documents or load the demonstration data.
4. Review financial KPIs and cash flow information.
5. Explore financial variances and simplified financial news.
6. Review suggested actions in the Action Execution Center.

## Project Objective

The objective of theCFO is to make financial information more accessible, understandable, and actionable through an interactive financial intelligence dashboard.

## Disclaimer

This application is an educational project developed as part of the NASSCOM AI Specialist – BFSI course. Demonstration data and rule-based analytical outputs are used in the current implementation. The application is not a substitute for professional financial advice.

