<h1 align="center">Hi, I'm Dhruv Pandey</h1>

<h3 align="center">
  Data Analytics &amp; Business Intelligence | Python, SQL &amp; Geospatial ML
</h3>

<p align="center">
  Final-year BCA (AI &amp; Data Science) student graduating in May 2027, turning messy real-world datasets into validated analysis, clear trade-offs, and decision-focused dashboards.
</p>

---

## About Me

- **Education:** BCA in Artificial Intelligence & Data Science, Graphic Era (Deemed to be University), Dehradun (`CGPA: 7.88 / 10`, no backlogs, graduating May 2027).
- **Focus Areas:** Data cleaning & validation, exploratory data analysis, SQL querying, model evaluation, and decision-focused dashboards.
- **Approach:** Grounded in evidence over headline metrics, with clear documentation of assumptions, validation protocols, and limitations.
- **Location:** Dehradun, Uttarakhand, India (Open to relocate).
- **Email:** [pandeydhruv92@gmail.com](mailto:pandeydhruv92@gmail.com)

---

## Featured Projects

### 1. HimShield: Landslide Susceptibility Analytics
**Python · Scikit-learn · XGBoost · SHAP · Streamlit · Geospatial**

Landslide susceptibility analysis for Uttarakhand covering **15,169** eligible points (**4,551** held-out test rows across **23** encoded features), pairing point-model evaluation with spatial validation and interpretability.

**Key Highlights**
- Evaluated SVM (RBF), Random Forest, and XGBoost on a stratified held-out split, surfacing an operational trade-off: Random Forest led on accuracy (**90.24%** vs. **87.08%**), while SVM **missed 14 fewer landslides** (**158** vs. **172** at a 0.5 threshold).
- Integrated a separately verified **5-fold spatial cross-validation** protocol (10 km blocks, 2 km exclusion buffer) alongside a random-group control to measure spatial generalization honestly.
- Built multi-page Streamlit dashboards with ROC/PR curves, confusion matrices, bootstrap comparisons, and aggregate RF SHAP feature-importance plots.
- Maintained transparent provenance, artifact integrity checks, and licence boundaries (raw/restricted datasets excluded from Git).

[GitHub Repository](https://github.com/DhruvNorthStar/HimShield)

---

### 2. AgniScope: Satellite Hotspot Analysis
**Python · pandas · DBSCAN / HDBSCAN · Streamlit · Geospatial**

Reproducible analysis codebase studying **NASA FIRMS `VIIRS_SNPP_SP`** thermal detections (**2019-2025**) across **13 districts in Uttarakhand**, using ESA WorldCover 2021 context.

**Key Highlights**
- Staged analytical pipeline covering boundary validation, row-level quality checks, seasonal spatial clustering (DBSCAN & HDBSCAN), and fixed-grid recurrence analysis.
- Six-page Streamlit dashboard source built to compare patterns across districts and seasons with strict startup/data-binding verification and low-memory safeguards.
- Includes synthetic-fixture pytest regression suite covering acquisition, spatial, clustering, recurrence, planning, and land-cover modules.
- Documents data provenance, spatial assumptions, and interpretation limits openly (source observations and derived bundles excluded from this code-only release).

[GitHub Repository](https://github.com/DhruvNorthStar/AgniScope)

---

### 3. Intrusion Detection System (ML)
**Python · pandas · NumPy · Scikit-learn · Streamlit · NSL-KDD**

End-to-end machine learning workflow for classifying malicious network traffic using the NSL-KDD dataset, built as a BCA mini project.

**Key Highlights**
- Preprocessing, feature encoding, training, and side-by-side evaluation of Random Forest, Decision Tree, and Logistic Regression classifiers.
- Generates confusion matrices, accuracy comparisons, and feature-importance plots automatically.
- Includes an interactive Streamlit dashboard for exploring evaluation results and running live predictions from uploaded CSV files.

[GitHub Repository](https://github.com/DhruvNorthStar/intrusion-detection-system-ml)

---

### 4. Tournament Bracket Manager
**HTML5 · CSS3 · JavaScript**

Zero-dependency browser-based esports bracket manager designed for quick event-day setup with no frameworks or installation.

**Key Highlights**
- Supports up to **24 teams** across **Single and Double Elimination** formats with **Best-of-1 / 2 / 3** scoring rules and automatic BYEs.
- Password-locked score editing, `localStorage` auto-save, plain-text result export, and JSON bracket import/export.

[GitHub Repository](https://github.com/DhruvNorthStar/tournament-bracket-esports)

---

## Tech Stack

**Languages & Data Analysis**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn" />
</p>

**SQL & Databases**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
</p>

**Reporting, BI & Geospatial**
<p>
  <img src="https://img.shields.io/badge/Microsoft_Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Microsoft Excel" />
  <img src="https://img.shields.io/badge/PowerPoint-B7472A?style=flat-square&logo=microsoftpowerpoint&logoColor=white" alt="PowerPoint" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white" alt="QGIS" />
</p>

**Tools & Fundamentals**
<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

---

## Certifications & Training

- **Python for Machine Learning Training** - Spoken Tutorial / EduPyramids, SINE, IIT Bombay (**98%**, Nov 2026)
- **Microsoft Excel for Data Analysis** - Udemy (Apr 2026)
- **The Complete MySQL Bootcamp** - Udemy (Apr 2026)
- **AWS Cloud Essentials** - Amazon Web Services (via Credly)
- **NPTEL** - Corporate Social Responsibility

---

## Currently Building & Learning

- Deepening **SQL** (CTEs, window functions, query analysis), **Microsoft Excel** (lookups, PivotTables, reporting), and **Power BI** (Power Query, DAX, data modelling).
- Preparing an applied healthcare / rare-oncology landscape analysis using public clinical-trial and orphan-drug datasets.

---

## Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/dhruv-pandey-1a5697249">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:pandeydhruv92@gmail.com">
    <img src="https://img.shields.io/badge/Email-181717?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/DhruvNorthStar">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<p align="center">
  <i>Validate the data. Question the headline metric. Focus on what actually matters.</i>
</p>
