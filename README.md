# IMDb Dataset Analysis | Data Analytics Portfolio Project

> A comprehensive data analysis of 150,000+ IMDb movies spanning multiple decades. This project demonstrates end-to-end data engineering, exploratory data analysis, SQL querying, and business intelligence visualization.

---

## 📊 Project Overview

This project analyzes a large-scale IMDb movie dataset to uncover trends, patterns, and insights in the film industry. The analysis pipeline includes data cleaning, exploratory data analysis using Python, advanced SQL queries, and interactive Power BI dashboards.

### Key Metrics
- **Dataset Size**: 150,000+ movie records
- **Time Period Covered**: Multiple decades (earliest to most recent releases)
- **Data Fields**: 8+ attributes including title, genre, runtime, release year, and more
- **SQL Queries**: 15+ analytical queries ranging from beginner to advanced

---

## 📁 Project Structure

```
IMDb-Data-Analytics-Project/
├── IMDB_Cleaned_Dataset.csv          # Cleaned and processed dataset (ready for analysis)
├── IMDb_Dataset__150000_Collection_.csv  # Raw original dataset
├── IMDb_Dataset.ipynb                # Python Jupyter notebook with EDA
├── IMDB.sql                          # 15+ SQL queries for data exploration
├── IMDB_Bi.pbix                      # Power BI dashboard and visualizations
└── README.md                         # Project documentation (this file)
```

---

## 🔧 Technologies & Tools

| Category | Tools |
|----------|-------|
| **Data Cleaning & EDA** | Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook |
| **Database & Querying** | SQL Server, T-SQL |
| **Business Intelligence** | Power BI, DAX |
| **Data Formats** | CSV |

---

## 📊 Dataset Description

### Source
IMDb movie dataset containing theatrical and streaming content metadata.

### Key Attributes
- **primaryTitle**: Movie or content title
- **titleType**: Type of content (movie, series, short, etc.)
- **startYear**: Release year
- **runtimeMinutes**: Duration in minutes
- **genres**: Genre classification (single or multiple)

### Data Quality
- **Original Records**: 150,000+
- **Cleaning Process**: Removed null values, standardized formats, validated data types
- **Final Dataset**: IMDB_Cleaned_Dataset.csv

---

## 🔍 Analysis Performed

### Python Analysis (Jupyter Notebook)
The `IMDb_Dataset.ipynb` notebook includes:
- Dataset loading and initial exploration
- Data quality assessment and cleaning
- Exploratory data analysis (EDA) with statistical summaries
- Visualizations using Matplotlib and Seaborn
- Trend analysis across time periods and genres

**Key Areas Covered:**
- Data shape and structure assessment
- Missing value analysis and handling
- Descriptive statistics
- Distribution analysis by genre and release year
- Runtime analysis and outlier detection

### SQL Analysis (15 Queries)

#### Beginner Level
1. **Count total movies** in the dataset
2. **List distinct content types** available
3. **Count unique genres** in the dataset
4. **Find oldest and newest** titles released

#### Intermediate Level
5. **Top 10 genres by movie count** - Which genres dominate the dataset?
6. **Top 10 genres by total runtime** - Which genres have the longest cumulative duration?
7. **Top 10 longest movies** - Identify extended-length films
8. **Production volume per year** - Track content creation trends
9. **Movie releases 2000-2023 by year** - Focus on recent decades with year-by-year breakdown
10. **Top 5 longest titles** - Extended-length content analysis
11. **Runtime ranking within each year** - Compare films within their release year (2015+)
12. **Year range analysis** - Calculate date span and unique years covered

#### Advanced Level
13. **Runtime statistics by title type** - Comparative analysis across content categories
14. **Average runtime by type with filters** - Titles with avg > 30 minutes, ranked
15. **Movies over 3 hours** - Identify extended-length theatrical releases

**Analysis Insights:**
- Genre distribution patterns in the dataset
- Runtime trends across different content types
- Production volume growth over time
- Longest and shortest content types

### Power BI Dashboard (IMDB_Bi.pbix)

Interactive visualizations including:
- **Genre distribution charts** - Visual breakdown of content by genre
- **Timeline analysis** - Production trends across decades
- **Runtime analysis** - Distribution and comparisons by type
- **Key metrics cards** - Total movies, average runtime, year range
- **Drill-down capabilities** - Filter by year, genre, and content type

---

## 🚀 How to Use This Project

### 1. **Explore the Data**
```bash
# Open the cleaned dataset
open IMDB_Cleaned_Dataset.csv
```

### 2. **Run Python Analysis**
```bash
# Install required packages
pip install pandas matplotlib seaborn jupyter

# Launch Jupyter Notebook
jupyter notebook IMDb_Dataset.ipynb
```

### 3. **Execute SQL Queries**
```sql
-- Create database and import data
CREATE DATABASE PROJECTDB;
USE PROJECTDB

-- Run queries from IMDB.sql
-- Queries are organized by difficulty level
-- Copy individual queries or entire script into SQL Server
```

### 4. **View Visualizations**
```bash
# Open Power BI file
open IMDB_Bi.pbix
# Requires Power BI Desktop (free version available)
```

---

## 💡 Key Findings

- **Genre Leaders**: Top genres identified by movie count and cumulative runtime
- **Timeline Trends**: Production volume changes across decades
- **Content Duration**: Average runtime varies significantly by content type
- **Data Range**: Dataset spans from earliest recorded titles to recent releases
- **Production Growth**: Observable trends in content creation over time

---

## 📈 Data Pipeline

```
Raw CSV Data
    ↓
[Python - Data Cleaning & EDA]
    ↓
Cleaned Dataset (CSV)
    ↓
├─→ [SQL Server - Query & Analysis]
│       ↓
│    Analytical Insights
│
└─→ [Power BI - Visualization]
        ↓
    Interactive Dashboard
```

---

## 🛠️ Data Cleaning Steps

1. **Loaded raw dataset** into Pandas DataFrame
2. **Identified and handled missing values** in key columns
3. **Validated data types** for numeric and categorical fields
4. **Removed duplicate entries** where applicable
5. **Standardized genre classifications** and title formatting
6. **Validated runtime values** (removed or corrected anomalies)
7. **Exported cleaned data** to new CSV for analysis and database import

---

## 📋 Requirements

### Software
- Python 3.8+ (for Jupyter notebook)
- SQL Server 2016+ (for SQL analysis)
- Power BI Desktop (for dashboard viewing) - [Free Download](https://powerbi.microsoft.com/downloads/)

### Python Libraries
```
pandas>=1.3.0
matplotlib>=3.4.0
seaborn>=0.11.0
jupyter>=1.0.0
```

---

## 📚 Project Insights & Skills Demonstrated

✅ **Data Engineering**: Loading, cleaning, and preprocessing large datasets  
✅ **Exploratory Data Analysis**: Statistical analysis and pattern detection  
✅ **SQL Expertise**: Complex queries, aggregations, window functions  
✅ **Data Visualization**: Creating meaningful charts and dashboards  
✅ **Business Intelligence**: Dashboard design and storytelling with data  
✅ **Documentation**: Clear, professional project documentation  

---

## 🔄 Future Enhancements

- [ ] Add rating and review sentiment analysis
- [ ] Implement predictive modeling for movie success
- [ ] Create genre-specific deep-dive analysis
- [ ] Add director and cast analysis
- [ ] Build automated ETL pipeline
- [ ] Deploy interactive web dashboard

---

## 📝 Notes

- The raw dataset (`IMDb_Dataset__150000_Collection_.csv`) is the original source; see the Jupyter notebook for cleaning methodology
- SQL queries are optimized for SQL Server and may require minor syntax adjustments for other databases
- Power BI dashboard includes interactive filters and drill-through functionality for detailed exploration
- All timestamps and year ranges are based on IMDb's release date data

---

## 👤 Author

**Shashvat**  
Data Analytics Enthusiast | Portfolio Project  
[LinkedIn](#) | [GitHub](#)

---

## 📄 License

This project is provided for portfolio and educational purposes.

---

**Last Updated**: June 2026  
**Status**: ✅ Complete and Ready for Portfolio Review
<img width="1376" height="772" alt="Screenshot 2026-06-06 103808" src="https://github.com/user-attachments/assets/d51c59c1-4f47-43d6-b5fa-8b1ca0a98b57" />
