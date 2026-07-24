# 🎯 E-Commerce Funnel Analysis

An end-to-end conversion funnel analysis project — from synthetic event-level data generation through Python EDA to an Excel funnel report and Power BI dashboard.

## 📊 Project Overview

This project simulates 10,000 user sessions moving through a 4-stage e-commerce funnel (**Browse → Add to Cart → Checkout → Purchase**), tracking device, region, marketing channel, product category, revenue, and bounce behavior at each stage.

**Overall funnel performance:**
| Stage | Sessions | Conversion Rate | Drop-off Rate |
|---|---|---|---|
| Browse | 10,000 | 100% | — |
| Add to Cart | 7,059 | 70.59% | 29.41% |
| Checkout | 3,524 | 35.24% | 50.08% |
| Purchase | 1,080 | 10.80% | 69.35% |

The biggest leak is between **Checkout and Purchase** (69% drop-off) — the key optimization target.

## 📁 Repository Structure

```
funnel-analysis/
├── data/
│   └── funnel_analysis_data.csv         # Raw event-level data (~21K rows, 10K users)
├── notebooks/
│   └── Funnel_Analysis.ipynb            # Full exploratory funnel analysis
├── reports/
│   └── funnel_analysis_report.xlsx      # Multi-sheet summary: Overall_Funnel,
│                                          # Channel_Performance, Regional_Analysis,
│                                          # Device_Performance, Product_Performance,
│                                          # Daily_Trends, Hourly_Patterns
├── dashboard/
│   └── Dashboard.pbix                   # Power BI dashboard file
├── images/
│   └── funnel_conversion_rates.png      # Overall funnel conversion chart
├── docs/
│   └── Dashboard_Blueprint.docx         # Dashboard design blueprint
├── scripts/
│   └── Funnel_data_generator.py         # Script used to generate the synthetic dataset
└── README.md
```

## 🧰 Tech Stack
- **Python** (pandas, Faker, matplotlib/seaborn) — data generation & EDA
- **Jupyter Notebook** — analysis workflow
- **Excel** — multi-dimensional funnel reporting
- **Power BI** — interactive dashboard

## 📈 Analysis Breakdown (Excel Report)
- **Overall_Funnel** — stage-by-stage conversion & drop-off
- **Channel_Performance** — conversion by marketing channel (Google Ads, Organic, Email, Social Media)
- **Regional_Analysis** — conversion by region (North, South, East, West)
- **Device_Performance** — conversion by device (Mobile, Desktop, Tablet)
- **Product_Performance** — conversion by category (Electronics, Fashion, Home, Beauty, Sports)
- **Daily_Trends** / **Hourly_Patterns** — time-based conversion trends

## 🚀 Getting Started

Clone the repo:
```bash
git clone https://github.com/<your-username>/funnel-analysis.git
cd funnel-analysis
```

Run the EDA notebook:
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/Funnel_Analysis.ipynb
```

Regenerate the dataset (optional):
```bash
pip install pandas faker
python scripts/Funnel_data_generator.py
```

Open `dashboard/Dashboard.pbix` in Power BI Desktop, or `reports/funnel_analysis_report.xlsx` in Excel, to explore the results.

## 📝 Dataset Fields
User_ID, Session_ID, Event (funnel stage), Timestamp, Device, Region, Channel, Product_Category, Revenue, Bounce_Flag.

## 📄 License
This project uses synthetically generated data for educational/portfolio purposes.
