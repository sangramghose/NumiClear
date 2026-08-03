# NumiClear

> **Your money, fully revealed.**

[![Status](https://img.shields.io/badge/status-active%20development-brightgreen)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()
[![Python](https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)]()
[![dbt](https://img.shields.io/badge/dbt-Analytics-FF694B?logo=dbt&logoColor=white)]()

---

## 💡 Overview

**NumiClear** is an AI-powered payment transparency platform that helps users understand where their money actually goes.

Modern payments are fragmented across UPI apps, bank accounts, wallets, subscriptions, cards, and foreign transactions. Hidden markups, cashback conditions, maintenance charges, and recurring payments make it difficult for consumers to know the true cost of every transaction.

NumiClear combines **Data Engineering, Machine Learning, Analytics Engineering, and Full-Stack Development** into one unified platform that ingests transaction data, uncovers hidden costs, predicts better payment options, and explains spending in plain language.

The project is designed as a production-style portfolio demonstrating end-to-end engineering—from ingestion pipelines to analytics dashboards and AI-powered recommendations.

---

# 🎯 Problem Statement

Millions of people use multiple payment methods every month:

- UPI
- Credit Cards
- Debit Cards
- Wallets
- Net Banking
- International Cards
- Subscriptions

Yet users still struggle to answer simple questions:

- Where did my money actually go?
- Which payment method cost me the least?
- Which cashback offer was genuinely worth using?
- How much did hidden forex markups cost me?
- Which subscriptions should I cancel?
- Why doesn't my bank statement match my expenses?

Existing finance apps mainly visualize transactions.

**NumiClear explains them.**

---

# 🚀 Core Features

## 🌍 1. True Forex Cost Engine

International payments often advertise:

> "Zero Forex Markup"

while still charging:

- Dynamic Currency Conversion
- Processing Fees
- Card Network Charges
- Bank Spreads
- GST
- Hidden Exchange Margins

NumiClear calculates the **true effective exchange rate** and recommends the cheapest payment option before making the transaction.

---

## 💳 2. Smart Cashback Decoder

Users upload:

- screenshots
- PDFs
- promotional offers
- emails

NumiClear extracts:

- minimum spend
- merchant restrictions
- validity
- payment network
- exclusions
- real cashback percentage

instead of making users read pages of fine print.

---

## 📊 3. Unified Spending Dashboard

Aggregate spending across

- UPI
- Wallets
- Credit Cards
- Debit Cards
- Bank Accounts

View:

- spending trends
- monthly categories
- recurring expenses
- fee history
- cashback earned
- savings generated

---

## 🤖 4. AI Transaction Classification

Raw transaction descriptions often look like:

```
UPI-9847328-AMZNPAY-XYZ
```

NumiClear converts them into

```
Amazon Pay
Shopping
```

using NLP-based merchant normalization.

---

## 📈 5. Expense Intelligence

Automatically identify

- spending spikes
- duplicate charges
- recurring subscriptions
- hidden fees
- unusual merchant activity

---

## 🔁 6. Subscription Manager

Track subscriptions including

- Netflix
- Spotify
- Prime
- Cloud Services
- Mobile Recharge
- OTT
- Insurance

Receive reminders before renewal and estimate annual subscription costs.

---

## 💰 7. Wallet Consolidation

View balances from multiple wallets in one dashboard.

Examples include:

- Paytm
- PhonePe
- Google Pay
- Amazon Pay
- Mobikwik

instead of checking every application individually.

---

# 🏗 System Architecture

```
                     External Sources
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
      ▼                    ▼                    ▼

   Bank CSVs         SMS Transactions      Cashback Offers

            ─────────────────────────────────────

                    Data Ingestion Layer

         Python • Pandas • FastAPI • ETL Pipelines

                            │

                            ▼

                  Data Transformation Layer

         Cleaning
         Standardization
         Merchant Mapping
         Currency Conversion
         Category Assignment

                            │

                            ▼

                 Analytics Warehouse

             PostgreSQL / DuckDB

                            │

         ┌──────────────────┼─────────────────┐
         ▼                  ▼                 ▼

    dbt Models        ML Pipelines      Feature Store

         ▼                  ▼                 ▼

  Hidden Fees      Cashback Decoder    Merchant NLP

                            │

                            ▼

                  FastAPI Backend APIs

                            │

                            ▼

                 React Dashboard Frontend

                            │

                            ▼

                    End User Insights
```

---

# 🧠 Machine Learning Components

## Merchant Classification

Predicts merchant names from noisy transaction descriptions.

Example:

```
UPI123-AMZN

↓

Amazon
```

---

## Cashback Extraction

Uses LLMs or Transformer models to extract

- eligibility
- cashback amount
- validity
- exclusions

from promotional text.

---

## Hidden Fee Prediction

Estimates

- forex spread
- bank markup
- processing cost
- GST

to determine actual transaction cost.

---

## Spending Categorization

Automatically labels transactions as

- Food
- Shopping
- Healthcare
- Utilities
- Travel
- Entertainment
- Education

---

## Anomaly Detection

Detects

- duplicate payments
- abnormal spending
- suspicious recurring charges
- unusual merchant behavior

---

# 📊 Analytics Engineering

Built using **dbt**.

Example Models

```
stg_transactions

↓

stg_cards

↓

stg_wallets

↓

fct_hidden_fees

↓

fct_cashback

↓

fct_monthly_spending

↓

dim_users

↓

dim_merchants

↓

Executive Dashboard
```

Example metrics:

- Monthly Spend
- Hidden Fees Saved
- Cashback Efficiency
- Category Trends
- Wallet Usage
- Merchant Frequency
- Subscription Costs

---

# 🛠 Technology Stack

## Backend

- Python
- FastAPI
- SQLAlchemy
- Alembic
- Pydantic

---

## Data Engineering

- Pandas
- DuckDB
- PostgreSQL
- Airflow
- Prefect

---

## Machine Learning

- Scikit-Learn
- Hugging Face Transformers
- MLflow
- OpenAI API
- Sentence Transformers

---

## Analytics

- dbt Core
- SQL
- DuckDB
- PostgreSQL

---

## Frontend

- React
- TypeScript
- Recharts
- Tailwind CSS

---

## Infrastructure

- Docker
- Docker Compose
- GitHub Actions
- Git

---

# 📁 Repository Structure

```
NumiClear
│
├── api/
│   ├── routes/
│   ├── main.py
│   └── __init__.py
│
├── analytics/
│   ├── models/
│   │   ├── marts/
│   │   └── staging/
│   ├── seeds/
│   └── dbt_project.yml
│
├── data/
│   ├── ingestion/
│   ├── transformation/
│   └── synthetic/
│
├── ml/
│   ├── models/
│   ├── notebooks/
│   └── inference/
│
├── web/
│   └── src/
│
├── docs/
│   └── architecture.md
│
├── infra/
│
├── .github/
│   └── workflows/
│
├── docker-compose.yml
├── requirements.txt
└── README.md
```

---

# 🚦 Project Roadmap

## Phase 1

- Repository Setup
- Architecture
- FastAPI Skeleton
- Docker
- GitHub Actions

---

## Phase 2

- Transaction Ingestion
- Synthetic Data Generator
- Merchant Mapping
- Currency Conversion

---

## Phase 3

- Hidden Fee Engine
- Cashback Engine
- Wallet Aggregation

---

## Phase 4

- Machine Learning
- Merchant Classification
- NLP Pipeline
- Spending Prediction

---

## Phase 5

- dbt Analytics Models
- Data Warehouse
- Dashboard Metrics

---

## Phase 6

- React Dashboard
- Authentication
- User Profiles
- Reports

---

## Phase 7

- Production Deployment
- Monitoring
- CI/CD
- Documentation

---

# 📌 Example Use Cases

### International Traveler

Compare actual forex costs before making a payment.

---

### Student

Track subscriptions and monthly expenses.

---

### Freelancer

Reconcile bank statements automatically.

---

### Family

View all wallets and recurring bills in one dashboard.

---

### Finance Enthusiast

Understand hidden charges and optimize cashback earnings.

---

# 📈 Future Enhancements

- OCR Receipt Scanner
- Voice Expense Assistant
- Investment Tracking
- Budget Forecasting
- Credit Score Insights
- Bill Negotiation Suggestions
- AI Financial Coach
- Open Banking Integration
- Real-time Bank APIs
- Multi-Currency Support

---

# 🎓 Learning Objectives

NumiClear is intentionally designed to showcase practical skills in

- Data Engineering
- Analytics Engineering
- Machine Learning
- API Development
- SQL
- ETL Pipelines
- Docker
- Cloud Deployment
- Data Warehousing
- System Design
- Software Architecture

rather than focusing on a single technology.

---

# 🤝 Contributing

Contributions, ideas, and discussions are welcome.

Future contribution guidelines and issue templates will be added as the project evolves.

---

# 📄 License

This project will be released under the MIT License.

---

# 👨‍💻 Author

**Sangram Keshari Ghose**

Computer Science Engineer • Data Engineer • AI Engineer

Building data-intensive products that combine analytics, machine learning, and scalable backend systems.

---

# ⭐ Project Vision

NumiClear aims to become an intelligent financial transparency platform that transforms fragmented payment data into actionable insights through modern data engineering and artificial intelligence.

The goal is not just to track expenses—but to help users **understand every rupee they spend**.

---

> **Currently under active development. Follow the repository to watch the platform evolve from architecture to production-ready AI-powered financial intelligence.**
