<!-- Header -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=00B4D8&center=true&vCenter=true&width=700&lines=Hi%2C+I'm+Efe+%F0%9F%91%8B;Data+Science+%26+AI+Engineering;Machine+Learning+%E2%80%A2+Computer+Vision+%E2%80%A2+NLP;LLMs%2C+RAG+%26+Agent+Systems;Data+Engineering+on+Databricks+%26+Spark" alt="Typing SVG" />

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=00B4D8&center=true&vCenter=true&width=620&lines=Computer+Engineering+%40+Ege+University;Building+end-to-end+AI+systems;Machine+Learning+%E2%80%A2+Computer+Vision+%E2%80%A2+NLP;LLMs%2C+RAG+%26+Agent+Systems;Data+Engineering+on+Databricks+%26+Spark" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://efecicekdagi.github.io/Efe-Cicekdagi-Portfolio/"><img src="https://img.shields.io/badge/Portfolio-0077b6?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/efe-cicekdagi"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:efe.cicekdagi.contact@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=EfeCicekdagi&style=for-the-badge&color=0077b6&label=PROFILE+VIEWS"/>
</p>

---

## 👨‍💻 About Me

Final-year Computer Engineering student at **Ege University** (English-medium, graduating June 2027), focused on **data science, machine learning and AI engineering**.

- 🏗️ I build **end to end**: data pipelines → models → evaluation → APIs and dashboards
- 🏦 Former **Data & Business Intelligence Intern at VakıfBank**: AML entity matching, a Databricks lakehouse and semi-structured data processing
- 🔬 I care about **honest evaluation**: leakage checks, baselines, calibration and testing on unseen groups
- 🧾 Currently working on my **senior thesis**: detecting inconsistencies in Turkish PDF and scanned invoices
- 🏆 **3rd place**, Samsung Innovation Campus GenAI for SDGs Hackathon (2026)
- 🤝 Open to **internship, part-time and new-graduate roles** in data science, AI and data engineering

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,opencv&theme=dark" /><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,docker,postgres,git,github,linux&theme=dark" /><br/>
  <img src="https://skillicons.dev/icons?i=c,cs,java,unity,vscode,pycharm&theme=dark" />
</p>

| Area | Tools |
|---|---|
| 🤖 **AI / ML** | PyTorch · TensorFlow · scikit-learn · Sentence Transformers · YOLOv11 · MediaPipe |
| 🧠 **NLP & LLMs** | Embeddings · Cross-encoder rerankers · RAG · Prompting |
| 🗄️ **Data Engineering** | Databricks · PySpark · Spark SQL · Medallion Architecture · Informatica PowerCenter |
| 🧮 **Databases** | PostgreSQL · pgvector · Oracle · PL/SQL |
| ⚙️ **Backend & Tools** | FastAPI · Docker · Git · Postman |
| 📊 **BI** | Qlik Sense · SAP BusinessObjects |

---

## 🚀 Featured Projects

### 🛡️ [FraudShield ML](https://github.com/EfeCicekdagi/fraudshield-ml)

<a href="https://github.com/EfeCicekdagi/fraudshield-ml"><img src="https://raw.githubusercontent.com/EfeCicekdagi/fraudshield-ml/main/docs/assets/screenshots/dashboard-overview.png" alt="FraudShield analyst dashboard" width="420" align="right"/></a>

End-to-end fraud detection platform: calibrated PyTorch model, FastAPI service, analyst dashboard, case management and monitoring.

- **0.74 PR-AUC** and **76% recall** at about 7 alerts per 1,000 transactions, on a temporal holdout of 918,000 transactions
- **Rejected a model with a perfect 1.0 PR-AUC** after tracing the score to data leakage
- On-demand Integrated Gradients explanations with reason codes

`PyTorch` `FastAPI` `PostgreSQL` `Docker` `Prometheus` `Grafana`

<br clear="right"/>

<table>
<tr>
<td width="50%" valign="top">

### 🔍 [AML Entity Matching](https://github.com/EfeCicekdagi/aml-entity-matching)
Matches company names in EFT descriptions with a watchlist using trigram, full-text and vector search, then reranks with a cross-encoder.

**Evaluated on 1,440 labeled synthetic transactions** against single-model baselines, with published error analysis.

`NLP` `Sentence Transformers` `pgvector` `PostgreSQL`

</td>
<td width="50%" valign="top">

### 🏪 [Retail Marketing Lakehouse](https://github.com/EfeCicekdagi/retail-marketing-lakehouse-databricks)
Medallion lakehouse on Databricks: 8 data sources and about 2.6M transactions, from raw files to dashboards.

**6 dimensions, 4 fact tables, 4 data marts and 85 data quality checks** with audit logging.

`Databricks` `PySpark` `Delta Lake` `Kimball`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 [Freezing of Gait Detection](https://github.com/EfeCicekdagi/deep-learning-based-time-series-analysis-for-freezing-of-gait-detection-in-parkinson-s-disease)
Detects gait freezing in **Parkinson's disease** from wearable sensors. Team course project; I was the project manager.

**0.58 mean F1 on unseen patients** with leave-one-subject-out cross-validation.

`TensorFlow` `Time Series` `Deep Learning`

</td>
<td width="50%" valign="top">

### 💊 [PlainLeaflet](https://github.com/EfeCicekdagi/plain-leaflet)
Turns medicine leaflets into plain-language cards for older adults, linking every sentence to its source. Hackathon team project, 🏆 3rd place.

**I built the data collection, the Streamlit UI and the drug-interaction check.**

`LLM` `Gemini API` `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏦 [Banking DWH & Data Mart](https://github.com/EfeCicekdagi/banking-dwh-data-mart-pipeline-with-pl-sql)
Star schema for banking transactions, loaded daily by PL/SQL stored procedures.

**Validation, deduplication, run and error logging, rollback on failure** and six reporting views.

`Oracle` `PL/SQL` `ETL`

</td>
<td width="50%" valign="top">

### 🌳 [Spark JSON Schema Analysis](https://github.com/EfeCicekdagi/spark-variant-json-root-child-analysis)
Parses nested JSON recursively with the Databricks `VARIANT` type.

**Maps parent-child relationships and rebuilds embedded tables** as typed Spark DataFrames.

`PySpark` `Databricks` `JSON`

</td>
</tr>
</table>

<details>
<summary><b>➕ More projects</b></summary>
<br/>

| Project | Description | Stack |
|---|---|---|
| [Solar Panel Fault Classification](https://github.com/EfeCicekdagi/Solar-Panel-Fault-Detection-with-YOLOv11-nano) | Recognizes six solar panel conditions from photos | `YOLO11n` |
| [Turkish PDF Summarizer & Quizzer](https://github.com/EfeCicekdagi/turkish-pdf-summarizer-quizzer) | Summarizes Turkish PDFs and generates quiz questions with local models | `mT5` `Streamlit` |
| [Wind Turbine Power Forecasting](https://github.com/EfeCicekdagi/Wind-Turbine-Power-Forecasting-with-LSTM) | Forecasts wind turbine power from SCADA data | `LSTM` |
| [Rock-Paper-Scissors](https://github.com/EfeCicekdagi/Rock-Paper-Scissor) | Webcam game with real-time hand gesture recognition | `OpenCV` `MediaPipe` |
| [Plus++ Interpreter](https://github.com/EfeCicekdagi/PlusPlusPlus_Language_Interpreter) | Command-line interpreter for the Plus++ language | `C` |

</details>

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=EfeCicekdagi&theme=tokyonight&hide_border=true" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=EfeCicekdagi&layout=compact&theme=tokyonight&hide_border=true" height="165"/>
</p>

<p align="center">
  <img src="https://ghchart.rshah.org/00b4d8/EfeCicekdagi" width="95%" alt="Contribution graph"/>
</p>

---

<p align="center">
  <i>“Data is the fuel, models are the engine — but evaluation is the steering wheel.”</i>
</p>
