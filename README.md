# 🌦️ Automated Data Pipeline
 
**ETL pipeline that pulls hourly weather data from the Open-Meteo API, cleans it with pandas, validates it and loads it into PostgreSQL.**
 
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
 
## 🔄 Architecture
 
```mermaid
flowchart LR
    A[Open-Meteo API] --> B[Extract<br/>requests]
    B --> C[Transform<br/>pandas]
    C --> D[Quality checks]
    D --> E[(Load<br/>PostgreSQL)]
```
 
## ✨ Features
 
- **Idempotent loads:** re-running the pipeline updates existing rows instead of duplicating them.
- **Quality gate:** data is checked before loading, so bad data never reaches the database.
- **Safe configuration:** credentials live in `.env`, never in code.
- **Tested:** unit tests with pytest.
 
## 🧰 Tech stack
 
Python · Requests · pandas · SQLAlchemy · PostgreSQL · pytest
 
## 🚀 Setup
 
1. Create a PostgreSQL database named `weather_db`.
2. Run `sql/create_tables.sql` in that database.
3. Create a `.env` file (do not commit it):
 
   ```env
   DB_USER=postgres
   DB_PASSWORD=your_password
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=weather_db
   ```
 
4. Install dependencies, run the pipeline and the tests:
 
   ```bash
   pip install -r requirements.txt
   python src/main.py
   python -m pytest
   ```
 
## 🗂️ Project structure
 
```
├── sql/create_tables.sql   # database schema
├── src/
│   ├── extract.py          # fetch data from the API
│   ├── transform.py        # clean and reshape data
│   ├── quality.py          # data quality checks
│   ├── load.py             # upsert into PostgreSQL
│   └── main.py             # run the full pipeline
├── tests/                  # unit tests
└── requirements.txt
```
 
## 🗺️ Next steps
 
- [ ] Schedule the pipeline with Apache Airflow
- [ ] Add more cities
 
## 📡 Data source
 
Weather data from [Open-Meteo](https://open-meteo.com/).
 
