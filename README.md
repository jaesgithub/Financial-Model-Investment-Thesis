<div align="center">

# 📊 Three-Statement Financial Model & Equity Research Platform

### Quantitative Equity Analysis with Python

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Code Style](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

**Automated financial modeling, DCF valuation, and investment thesis generation for equity research**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Methodology](#-methodology) • [Demo](#-demo)

</div>

---

## 🎯 Overview

A comprehensive Python-based investment research platform that automates the creation of three-statement financial models, performs DCF valuations, and generates equity investment theses. Built specifically for analyzing growth and speculative stocks like **QBTS (D-Wave Quantum Inc.)**.

This project combines **quantitative financial modeling** with **qualitative research** to produce professional-grade investment analysis, empowering you to make data-driven long/short decisions.

---

## ✨ Features

### 📈 Quantitative Analysis
- **Three-Statement Financial Model** - Integrated Income Statement, Balance Sheet, and Cash Flow Statement with automatic linking
- **5-Year Financial Forecasting** - Project revenue, margins, cash flows with customizable assumptions
- **DCF Valuation** - Discounted Cash Flow model with WACC calculation and terminal value
- **Financial Ratio Analysis** - 20+ key metrics across profitability, liquidity, solvency, and efficiency
- **Scenario Analysis** - Test bull, base, and bear cases with sensitivity analysis

### 📰 Qualitative Research
- **Automated Data Collection** - Pull financial statements from SEC Edgar and Yahoo Finance
- **News Sentiment Tracking** - Monitor recent developments and catalysts
- **Competitive Positioning** - Industry benchmarking and peer comparison
- **Management Analysis** - Track insider ownership and capital allocation

### 📝 Investment Thesis Generation
- **One-Page Equity Thesis** - Automated thesis template with long/short recommendation
- **Price Target Calculation** - Time-based targets with catalyst timeline
- **Risk Assessment** - Identify key risks and downside scenarios

### 🎨 Interactive Dashboard
- **Streamlit Web App** - Real-time interactive financial model
- **Dynamic Visualizations** - Plotly charts for forecast trends and valuation
- **Excel Export** - Download complete model for offline analysis

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Core Language** | Python 3.8+ |
| **Data Collection** | `yfinance`, `requests`, `beautifulsoup4`, `sec-edgar-downloader` |
| **Data Processing** | `pandas`, `numpy`, `openpyxl` |
| **Financial Modeling** | `pandas`, `scipy` |
| **Visualization** | `plotly`, `matplotlib`, `seaborn` |
| **Dashboard** | `streamlit` |
| **PDF Parsing** | `pdfplumber`, `PyPDF2` |

---

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- VS Code (recommended) with Python extension
- Git

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/qbts-financial-model.git
cd qbts-financial-model
