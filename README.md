# NumiClear

> **Your money, fully revealed.**

[![Status](https://img.shields.io/badge/status-active%20development-brightgreen)]()
[![Development](https://img.shields.io/badge/development-in%20progress-orange)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()
[![Python](https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)]()
[![dbt](https://img.shields.io/badge/dbt-analytics-FF694B?logo=dbt&logoColor=white)]()

---

## 💡 Overview

**NumiClear** is an AI-powered payment transparency platform that helps users understand where their money actually goes.

Modern payments are fragmented across UPI apps, bank accounts, wallets, subscriptions, cards, and international transactions. Hidden markups, cashback conditions, recurring payments, and complex fee structures make it difficult for users to understand the true cost of every purchase.

NumiClear is being built as a **production-style full-stack data platform** that combines **Data Engineering, Analytics Engineering, Machine Learning, and Full-Stack Development** to ingest financial data, uncover hidden costs, recommend smarter payment decisions, and explain spending in plain language.

The goal is to demonstrate modern software engineering practices while solving a real-world financial transparency problem.

---

# 🚧 Project Status

This project is currently under active development.

## ✅ Completed

- Repository architecture
- Monorepo project structure
- Initial system design
- Technical documentation
- Development roadmap

## 🚧 In Progress

- FastAPI backend
- Synthetic transaction generator
- Hidden fee calculation engine
- Database schema
- Analytics models

## 📅 Planned

- React dashboard
- AI transaction classifier
- Cashback extraction engine
- Wallet aggregation
- Subscription analytics
- Production deployment

---

# 🎯 Problem Statement

Consumers now use multiple payment methods every month:

- UPI
- Credit Cards
- Debit Cards
- Wallets
- Net Banking
- International Cards
- Buy Now Pay Later
- Subscriptions

Yet users still struggle to answer simple questions:

- Where did my money actually go?
- Which payment method was cheapest?
- Which cashback offer was actually worth using?
- How much did hidden forex charges cost me?
- Which subscriptions should I cancel?
- Why doesn't my bank statement match my expenses?

Most finance apps visualize transactions.

**NumiClear explains them.**

---

# 🚀 Planned Features

## 🌍 True Forex Cost Engine

Estimate the real cost of international transactions by considering:

- Bank spreads
- Network fees
- GST
- Dynamic Currency Conversion
- Processing charges
- Hidden markups

Recommend the most cost-effective payment method before a purchase.

---

## 💳 Smart Cashback Decoder

Upload:

- Screenshots
- PDFs
- Promotional emails
- Offer pages

Automatically extract:

- Cashback amount
- Minimum spend
- Merchant restrictions
- Validity
- Exclusions
- Effective savings

---

## 📊 Unified Spending Dashboard

Aggregate spending across:

- UPI
- Wallets
- Credit Cards
- Debit Cards
- Bank Accounts

Visualize:

- Monthly spending
- Category breakdowns
- Hidden fees
- Cashback earned
- Savings generated
- Wallet balances

---

## 🤖 AI Transaction Classification

Convert raw transaction descriptions into clean merchant names and categories using NLP.

Example:

```
UPI-9847328-AMZNPAY

↓

Amazon Pay

Shopping
```

---

## 📈 Expense Intelligence

Identify:

- Duplicate transactions
- Spending spikes
- Hidden charges
- Recurring subscriptions
- Unusual merchant activity

---

## 🔁 Subscription Manager

Track recurring payments.

Receive reminders before renewals.

Estimate annual subscription costs.

---

## 💰 Wallet Consolidation

View balances from multiple wallets in a single dashboard for a unified financial overview.

---

# 🏗 Planned System Architecture

```text
                    External Data Sources
                            │
     ┌──────────────────────┼──────────────────────┐
     ▼                      ▼                      ▼

 Bank Statements      SMS Transactions      Cashback Offers

                 Data Ingestion Layer

              Python • ETL • Pandas

                        │

                        ▼

            Data Transformation Layer

      Cleaning • Validation • Standardization

                        │

                        ▼

              PostgreSQL / DuckDB

                        │

      ┌─────────────────┼─────────────────┐
      ▼                 ▼                 ▼

   dbt Models      ML Pipelines      Feature Store

      ▼                 ▼                 ▼

Analytics APIs     AI Services     Recommendation Engine

                        │

                        ▼

                FastAPI REST API

                        │

                        ▼

                 React Dashboard
```

---

# 🧠 Planned Machine Learning Components

- Merchant Classification
- Cashback Offer Extraction
- Spending Categorization
- Hidden Fee Prediction
- Subscription Detection
- Anomaly Detection

---

# 📊 Analytics Engineering

Analytics will be built using **dbt Core**.

Planned models include:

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
```

Planned dashboard metrics:

- Monthly Spend
- Hidden Fees Saved
- Cashback Efficiency
- Merchant Analytics
- Spending Trends
- Wallet Usage
- Subscription Costs

---

# 🛠 Technology Stack

## Backend

- Python
- FastAPI
- SQLAlchemy
- Alembic
- Pydantic

## Data Engineering

- Pandas
- PostgreSQL
- DuckDB
- Airflow
- Prefect

## Machine Learning

- Scikit-Learn
- Hugging Face Transformers
- Sentence Transformers
- MLflow

## Analytics

- dbt Core
- SQL

## Frontend

- React
- TypeScript
- Tailwind CSS
- Recharts

## Infrastructure

- Docker
- Docker Compose
- GitHub Actions

---

# 📁 Repository Structure

```text
NumiClear
│
├── api/
├── analytics/
├── data/
├── docs/
├── infra/
├── ml/
├── web/
├── .github/
├── docker-compose.yml
├── requirements.txt
└── README.md
```

---

# 🌐 Planned API Endpoints

```http
GET    /health
GET    /transactions
POST   /transactions/upload
POST   /compute-hidden-fees
POST   /cashback/decode
GET    /dashboard
```

---

# 🗄 Planned Database Schema

Core entities:

- Users
- Transactions
- Cards
- Wallets
- Merchants
- Forex Rates
- Cashback Offers
- Subscriptions

---

# 🧱 Engineering Principles

- Modular Architecture
- API-First Development
- Clean Code
- Domain-Driven Design
- Version-Controlled Analytics
- Testable ETL Pipelines
- Containerized Development
- Infrastructure as Code

---

# 🎯 Repository Goals

- Demonstrate production-grade Data Engineering
- Showcase scalable backend architecture
- Build reusable APIs
- Apply Analytics Engineering with dbt
- Integrate Machine Learning into financial workflows
- Follow modern software engineering best practices

---

# 🚦 Development Roadmap

### Phase 1

- Repository setup
- Architecture
- Documentation
- FastAPI skeleton

### Phase 2

- Data ingestion
- Synthetic dataset generator
- Database schema

### Phase 3

- Hidden fee engine
- Wallet aggregation
- Cashback parser

### Phase 4

- Machine Learning
- Merchant classifier
- NLP pipeline

### Phase 5

- dbt analytics
- Data warehouse
- Dashboard metrics

### Phase 6

- React frontend
- Authentication
- Reporting

### Phase 7

- Docker deployment
- CI/CD
- Monitoring
- Documentation

---

# 📸 Screenshots

Dashboard previews will be added as development progresses.

---

# 🚀 Live Demo

Coming Soon

---

# 📚 API Documentation

Coming Soon

---

# 📌 Example Use Cases

- International travelers comparing forex costs
- Students tracking monthly spending
- Freelancers reconciling transactions
- Families managing subscriptions
- Professionals optimizing cashback and payment methods

---

# 🔮 Future Enhancements

- OCR Receipt Scanner
- Voice Expense Assistant
- Budget Forecasting
- Investment Tracking
- Credit Score Insights
- AI Financial Coach
- Open Banking APIs
- Multi-Currency Support

---

# 💼 Skills Demonstrated

- Python
- FastAPI
- SQL
- PostgreSQL
- Docker
- Data Engineering
- Analytics Engineering
- Machine Learning
- ETL Pipelines
- REST APIs
- dbt
- Pandas
- GitHub Actions
- React
- TypeScript
- System Design

---

# 🤝 Contributing

Contributions, ideas, and discussions are welcome.

Contribution guidelines will be added as the project matures.

---

# 📄 License

This project will be released under the MIT License.

---

# 👨‍💻 Author

**Sangram Keshari Ghose**

Computer Science Engineering Student | Data Engineering | AI Engineering

Building scalable data-intensive applications that combine analytics, machine learning, and modern backend engineering.

---

# ⭐ Vision

NumiClear aims to become an intelligent financial transparency platform that transforms fragmented payment data into actionable insights using Data Engineering, Analytics Engineering, and Artificial Intelligence.

Rather than simply tracking expenses, NumiClear is being built to help users **understand every rupee they spend**.

---

> **This repository is under active development. New features, APIs, analytics models, and dashboards will be added incrementally as the project evolves into a production-ready financial intelligence platform.**