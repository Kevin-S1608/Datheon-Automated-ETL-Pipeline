# ⚙️ Automated ETL Pipeline

### Datheon — Python for Data Engineering & Automation Internship

An end-to-end Python ETL project that extracts raw sales data, transforms and validates records, loads the processed data into SQLite, and generates sales reports.

## ✨ Features
- 📥 CSV data extraction with Pandas
- 🧹 Data cleaning, validation, and transformation
- 🗄️ SQLite database loading with UPSERT support
- 🔄 Duplicate-safe processing
- 📊 Timestamped sales report generation
- 📝 Execution logging and error handling
- ⏰ Daily scheduling support

## 🧰 Tech Stack
Python 3.11 · Pandas · SQLite · Schedule · CSV · Logging

## 🗂️ Project Structure
```text
Datheon-Automated-ETL-Pipeline/
├── data/
│   └── raw_data.csv
├── src/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   ├── pipeline.py
│   ├── report.py
│   └── scheduler.py
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ ETL Workflow
| Stage | Description |
|---|---|
| 1️⃣ Extract | Read raw sales records from CSV |
| 2️⃣ Transform | Clean, validate, and calculate sales values |
| 3️⃣ Load | Store processed records in SQLite |
| 4️⃣ Report | Generate sales summaries and CSV output |

## 🚀 Setup & Run
```bash
git clone https://github.com/Kevin-S1608/Datheon-Automated-ETL-Pipeline.git
cd Datheon-Automated-ETL-Pipeline
python -m venv venv
```

Activate on Windows:
```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies and run:
```bash
pip install -r requirements.txt
python main.py
```

Start the daily scheduler:
```bash
python main.py --mode schedule
```
The scheduler runs daily at 09:00 AM while the process remains active.

## 📈 Sample Execution Results
| Metric | Result |
|---|---:|
| Records extracted | 10 |
| Records transformed | 10 |
| Records loaded | 10 |
| Total quantity sold | 29 |
| Total revenue | ₹214,600 |
| Unique order IDs | 10 |

### Regional Revenue
| Region | Revenue |
|---|---:|
| Chennai | ₹130,000 |
| Bangalore | ₹64,000 |
| Hyderabad | ₹15,700 |
| Coimbatore | ₹4,900 |

## 🎓 Internship
- **Organization:** Datheon
- **Program:** Python for Data Engineering & Automation Internship
- **Internship ID:** DT-2026-4V72U
- **Project:** Automated ETL Pipeline

---
Created by **S Kevin Sundar**.