# jaffle-shop Learning Project

This repository documents my personal learning journey in data engineering and dbt (data build tool).

I study one chapter of theory at a time, and then run a real GitHub project to reinforce the concepts.  
This project corresponds to my learning of:

- Structured data
- Metadata and datasets
- Data modeling (staging → marts)
- ELT architecture
- dbt tests, documentation, and lineage

The original project is the official **dbt-labs/jaffle-shop**, which I preserved under the `/original` directory.  
All rights belong to the original authors.  
My modifications include learning notes, explanations, and experiments.

---

## 📚 Learning Goals

- Understand how structured data is transformed into analytical datasets  
- Learn dbt project structure and layered modeling  
- Practice ELT workflows  
- Explore metadata-driven documentation and lineage  
- Strengthen understanding of data engineering fundamentals  

---

## 🏗️ Project Structure

jaffle-shop-learning/
│
├── README.md                ← My learning notes (this file)
├── original/                ← Original jaffle-shop README
│
├── models/                  ← dbt models (staging + marts)
├── seeds/                   ← Raw structured datasets (CSV)
├── macros/                  ← Reusable SQL logic
├── tests/                   ← Data quality checks
└── dbt_project.yml


---

## 🧠 What I Learned

- How dbt fits into the ELT pipeline  
- How staging → marts modeling works  
- How metadata drives documentation and lineage  
- How dbt tests ensure data quality  
- How to run a complete dbt project locally  
- How to interpret dbt docs and lineage graphs  

---

## 🧭 Reference

- Original project: dbt-labs/jaffle-shop  
- My learning notes and experiments  
- Data engineering fundamentals (structured data, metadata, datasets, modeling)

---

## 🚀 Next Steps

- Add more models and tests  
- Try Airflow / Prefect for orchestration  
- Learn Spark for large-scale processing  
- Explore data lakehouse (Iceberg / Delta)
