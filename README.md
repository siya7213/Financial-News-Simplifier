# Financial News Simplifier

Turn dense financial headlines, earnings updates, and market commentary into clear, jargon-free takeaways in seconds.

**Live App:** [https://financial-news-simplifier-fwnkhzjwezh2tnxnz4thvn.streamlit.app/](https://financial-news-simplifier-fwnkhzjwezh2tnxnz4thvn.streamlit.app/)

---

## Problem Statement & BFSI Use Case

### Problem Statement
Financial news is often packed with technical jargon, macro-economic acronyms, and dense filings that slow down comprehension for retail investors, students, and early-career analysts. Reading multiple articles across markets can be time-consuming and overwhelming when trying to grasp what actually changed and why it matters.

### BFSI Use Case
In the **Banking, Financial Services, and Insurance (BFSI)** sector, timely and accurate information consumption is essential across several workflows:
* **Retail Wealth & Advisory:** Helps relationship managers and retail investors quickly understand rate decisions, earnings reports, and sector news in plain language.
* **Client Onboarding & Financial Literacy:** Lowers the barrier for new market participants learning how macroeconomic events impact equities, bonds, or mutual funds.
* **Analyst & Operations Triage:** Provides rapid summaries and key takeaways before diving into full regulatory filings, research notes, or earnings transcripts.

---

## Tech Stack & Architecture

### Tech Stack
* **Frontend / UI:** Streamlit
* **Language:** Python
* **LLM / NLP Layer:** LLM API / text summarization & simplification pipeline *(update with your specific model/provider, e.g., Gemini / OpenAI / Hugging Face)*
* **Data / News Input:** User-pasted articles/headlines or news feed integration *(update if fetching live feeds)*
* **Deployment:** Streamlit Community Cloud 

### Architecture Overview

```text
+-----------------------+       +-------------------------------+       +-----------------------+
|   User / BFSI Reader  | ----> |   Streamlit Web App (app.py)  | ----> |  LLM / NLP Engine     |
| (Paste text / select  |       |  - Input validation & layout  |       |  - Plain-English      |
|  news or parameters)  |       |  - Prompt orchestration       |       |    simplification     |
+-----------------------+       |  - Structured output display  |       |  - Key takeaways      |
                                +-------------------------------+       +-----------------------+
                                                |
                                                v
                                +-------------------------------+
                                |  Simplified Summary & Impact  |
                                |  (Jargon-free explanation)    |
                                +-------------------------------+

