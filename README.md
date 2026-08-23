# Smell-ml-web 

A machine learning-powered web platform designed to detect and analyze rarely studied code smells (such as *Middle Man* and *Speculative Generality*) in source code to improve software maintainability and quality.

---

##  Key Features

* **Code Smell Detection:** Employs machine learning classification models to identify structural anti-patterns and code smells.
* **Targeted Metrics:** Specifically focuses on detecting complex code smells like *Middle Man* and *Speculative Generality* that standard linters often miss.
* **Interactive Web Interface:** Provides an intuitive dashboard for developers to inspect code snippets and view analysis feedback.
* **Automated Evaluation:** Streamlines the process of static analysis and metric extraction for cleaner codebases.

---

## Tech Stack

* **Frontend:** HTML, CSS, JavaScript / React (UI Components & Dashboard)
* **Backend:** Python (Flask / FastAPI)
* **Machine Learning & Analysis:** Scikit-learn, Pandas, Metric Extractors

---

## Project Structure

```text
├── backend/          # Python backend, ML models, and smell-detection logic
├── frontend/         # Web interface and UI components
├── dataset/          # Training and evaluation data for code smells
├── models/           # Serialized machine learning models (.pkl / .h5)
├── requirements.txt  # Python package dependencies
└── README.md
