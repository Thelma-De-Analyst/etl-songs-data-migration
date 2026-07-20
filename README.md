# Songs Database ETL & Data Migration Pipeline

This project demonstrates a complete End-to-End ETL (Extract, Transform, Load) pipeline built using Python. It handles extracting unstructured/raw musical track data, performing cleanups, and migrating data across different database relational engines.

## 🛠️ Tech Stack & Tools Used
* **Language:** Python 3.11
* **Libraries:** Pandas, SQLAlchemy, Matplotlib, PyArrow
* **Databases:** MySQL (Source), PostgreSQL (Target Destination)

## 🔄 Pipeline Workflow
1. **Extraction:** Connected to a local MySQL server instance to extract over 10,000 raw song track records.
2. **Transformation:** 
   * Removed 5,309 records containing missing or invalid `year_released` parameters.
   * Filtered and dropped anomalous metrics (e.g., zero values in track tempos and positive decibel outputs in loudness columns).
   * Optimized memory consumption by converting categorical structural types down to specific object schemas (`int16`, `float16`, and explicit strings).
3. **Loading & Migration:** Migrated the 4,674 fully scrubbed datasets directly into a transactional PostgreSQL production environment.

## 📊 Data Visualization Insights
The repository code produces dynamic trend analyses showing structural compression shifts and historical trends, charting the average loudness curves of records over time spanning from 1920 to 2010.
