<!-- ═══════════════════════════════════════════════
     NOOR AKHTAR | GITHUB PROFILE  (v2 + Lead Automation)
     Theme: Obsidian / Crimson / Violet
════════════════════════════════════════════════ -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:08080D,50:241024,100:7F1D35&height=240&section=header&text=NOOR%20AKHTAR&fontSize=64&fontColor=FFFFFF&fontAlignY=38&desc=DATA%20ANALYST%20%C2%B7%20AI%20AUTOMATION%20%C2%B7%20BUSINESS%20INTELLIGENCE&descSize=15&descColor=E879A0&descAlignY=58&animation=fadeIn"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=900&color=E879A0&center=true&vCenter=true&width=720&lines=I+turn+raw+data+into+decisions.;I+build+automation+pipelines+and+dashboards.;SQL+%C2%B7+Python+%C2%B7+n8n+%C2%B7+Power+BI+%C2%B7+Excel"/>

<br/>

<a href="https://linkedin.com/in/noorakhtar30"><img src="https://img.shields.io/badge/LinkedIn-Connect-18181B?style=for-the-badge&logo=linkedin&logoColor=E879A0"/></a>
<a href="mailto:mohammadnoor3008@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-18181B?style=for-the-badge&logo=gmail&logoColor=E879A0"/></a>
<a href="https://github.com/noor-akhtar?tab=repositories"><img src="https://img.shields.io/badge/Repositories-Explore-18181B?style=for-the-badge&logo=github&logoColor=E879A0"/></a>

<br/>

<img src="https://img.shields.io/badge/Open_to_work-Data_Analyst_%C2%B7_AI_Automation_%C2%B7_BI-7F1D35?style=flat-square"/>
<img src="https://img.shields.io/badge/Based_in-Hyderabad,_India-241024?style=flat-square"/>

</div>

---

## 👋 About me

I'm a **Data Analyst** with an **MCA in Artificial Intelligence & Data Science**. I like the part of analytics where messy data becomes a clear answer a business can act on — and building automation pipelines that make it happen end to end.

Right now I'm a **Data Analyst Intern at PriyaQubit Private Limited**, working with SQL, Power BI, Python, and LLM-assisted prototypes.

> **My process:** Understand the business → Explore the data → Find the story → Automate the workflow → Communicate the insight.

| | |
|---|---|
| 🎯 **Focus** | Business Intelligence · AI/Workflow Automation · Data Storytelling |
| 🎓 **Education** | MCA, AI & Data Science (2023–2025) · BCA, Data Science (2020–2023) |
| 🔭 **Currently** | Building healthcare analytics dashboards and n8n + FastAPI automation pipelines |
| 🌱 **Learning** | Advanced DAX, data modelling, FastAPI architecture, analytics engineering |
| 📫 **Reach me** | [LinkedIn](https://linkedin.com/in/noorakhtar30) · [Email](mailto:mohammadnoor3008@gmail.com) |

---

## 🧰 Tech stack

<div align="center">

| Area | Tools |
|:--|:--|
| **Querying & Analysis** | ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) |
| **Business Intelligence** | ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Measures-24202B?style=flat-square) ![Power Query](https://img.shields.io/badge/Power_Query-ETL-24202B?style=flat-square) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) |
| **Automation & Backend** | ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![Groq API](https://img.shields.io/badge/Groq_API-F55036?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |
| **Visualization & AI** | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![LLM Tool Calling](https://img.shields.io/badge/LLM_Tool_Calling-241024?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-7F1D35?style=flat-square) |
| **Workflow** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |

</div>

---

## 📊 Selected work

<table>
<tr>
<td width="100%" colspan="2" valign="top">

### ⚡ Lead Qualification Automation Pipeline
End-to-end automation system that receives business enquiries via webhook, validates and normalizes them, extracts structured requirements with Groq LLM, scores leads using deterministic Python rules, updates Google Sheets CRM, and creates Gmail draft replies — with dedupe, retries, and failure alerting.

- **Pipeline:** Webhook → FastAPI validate/normalize → SHA-256 dedupe → Groq structured extraction → deterministic scoring → Google Sheets CRM → Gmail draft
- **Reliability:** 3× retries with backoff + n8n Error Handler workflow that emails node, error, and execution link on failure
- **Evaluation:** 20-row hand-labelled set (spam, gibberish, Hinglish, prompt injection) — 100% JSON validity, 100% category/intent accuracy, 95% urgency accuracy; 13 passing pytest tests
- **Design rule:** LLM only extracts text; scoring is deterministic and returns explainable reason codes

`n8n` `FastAPI` `Groq LLM` `Pydantic` `Python` `Google Sheets API` `Gmail API` `pytest`

[**View project →**](https://github.com/noor-akhtar/lead-automation)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💊 Pharma Demand & Inventory Intelligence
Healthcare analytics combining climate, medicine demand, inventory and supply data to support stocking decisions.

- Python ETL pipeline → MySQL
- Demand forecasting and inventory KPIs
- Power BI dashboards

`Python` `MySQL` `Power BI`

[**View project →**](https://github.com/noor-akhtar/lifeline-pharma-bi)

</td>
<td width="50%" valign="top">

### ✈️ SkyOps Intelligence Platform
Airline analytics built on ~3 million flight records from 2019–2025.

- Flight operations and delay analysis
- KPI monitoring with interactive reports
- Star-schema data model and DAX measures

`Power BI` `DAX` `Data Modelling`

[**View project →**](https://github.com/noor-akhtar?tab=repositories)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛒 Olist Sales & Customer Intelligence
End-to-end analysis of the Olist e-commerce dataset covering 99K+ orders.

- SQL analysis of sales and customer behaviour
- Trend and cohort-style insights
- Power BI reporting

`SQL` `Power BI`

[**View project →**](https://github.com/noor-akhtar/ecom-bi)

</td>
<td width="50%" valign="top">

### 💬 WhatsApp Chat Analyzer
Interactive app that turns an exported WhatsApp chat into visual insights.

- Message activity and user engagement
- Word, emoji and timeline analysis
- Streamlit web interface

`Python` `Streamlit`

[**View project →**](https://github.com/noor-akhtar?tab=repositories)

</td>
</tr>
</table>

<div align="center">

<a href="https://github.com/noor-akhtar?tab=repositories"><img src="https://img.shields.io/badge/See_all_projects-8B3157?style=for-the-badge&logo=github&logoColor=white"/></a>

</div>

---

## 🔍 How I approach a project

```text
 Business question  →  Data cleaning  →  SQL / Python analysis  →  Automation / Power BI  →  Recommendation
 (what decision?)      (Power Query)      (KPIs, trends)            (n8n / DAX, storytelling)  (what to do next)
