# 🌍⚖️ AI Ethics Assignment — Designing Responsible and Fair AI Systems

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![AI Fairness 360](https://img.shields.io/badge/AI%20Fairness%20360-Latest-orange.svg)](https://aif360.mybluemix.net/)

This project explores **ethical AI design**, focusing on fairness, transparency, and accountability using IBM’s **AI Fairness 360** toolkit.  
The goal is to audit and mitigate bias in real-world datasets — specifically the **COMPAS Recidivism Dataset** — and demonstrate practical ethical principles for AI.

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Example Results](#-example-results)
- [Tools Used](#-tools-used)
- [Ethical Guidelines Applied](#-ethical-guidelines-applied)
- [Author](#-author)
- [License](#-license)

---

## 🧠 Overview

AI systems influence decisions about credit, employment, and justice.  
Without ethical safeguards, they risk reinforcing human bias.  
This assignment follows **EU AI Ethics Guidelines** emphasizing:
- **Fairness**
- **Transparency**
- **Explainability**
- **Accountability**
- **Human agency and oversight**

---

## 📊 Dataset

**Dataset Used:** COMPAS Recidivism Dataset  
**Source:** [ProPublica Analysis](https://github.com/propublica/compas-analysis)

The dataset contains demographic and criminal history information about defendants used to predict reoffending likelihood.

---

## ⚙️ Project Structure

```
AI-Ethics-Fairness/
│
├── 📁 notebooks/
│   └── 01_bias_audit.ipynb          # Main analysis notebook
│
├── 📁 reports/
│   ├── ai_ethics_report.md          # Detailed ethics report
│   └── ethical_ai_healthcare.md     # Healthcare AI ethics
│
├── 📄 ai_ethics_report.pdf          # PDF version of report
├── 📄 Dockerfile                    # Container configuration
├── 📄 requirements.txt              # Python dependencies
├── 📄 .gitignore                    # Git ignore rules
└── 📄 README.md                     # This file
```

---

## 🧩 Installation

### Prerequisites
- Python 3.8 or higher
- Git

### Setup Instructions

```bash
# Clone the repository
git clone https://github.com/<your-username>/ai-ethics-assignment.git
cd ai-ethics-assignment

# Create a virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

---

## 🚀 Usage

### Option 1: Local Python Environment

```bash
# Run the audit script
python src/audit_fairness.py
```

or open the notebook:

```bash
jupyter notebook notebooks/01_bias_audit.ipynb
```

### Option 2: Docker Container

```bash
# Build the Docker image
docker build -t ai-ethics-fairness .

# Run the container
docker run -it --rm -p 8888:8888 ai-ethics-fairness

# Access Jupyter at http://localhost:8888
```

---

## 📈 Example Results

**Classification Report:**
```
              precision    recall  f1-score   support
0.0             0.68      0.74      0.71      1012
1.0             0.65      0.58      0.61       839
accuracy        0.67
```

**Fairness Metrics:**
```
Before Mitigation:
 - Mean difference: -0.097
 - Disparate impact: 0.840

After Mitigation (Reweighing):
 - Mean difference: 0.000
 - Disparate impact: 1.000
```

---

## 🧮 Tools Used

- **Python 3.12**
- **AI Fairness 360**
- **Scikit-learn**
- **Pandas / Matplotlib**
- **Jupyter Notebook**

---

## ⚖️ Ethical Guidelines Applied

- **Justice:** Ensuring equal outcomes across groups.  
- **Non-maleficence:** Avoiding harm via biased predictions.  
- **Autonomy:** Respecting individuals’ data rights.  
- **Sustainability:** Responsible compute and data use.

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 🙏 Acknowledgments

- **IBM AI Fairness 360** team for the comprehensive toolkit
- **ProPublica** for making the COMPAS dataset publicly available
- **PLP Academy** for the AI for Software Engineering program
- The open-source community for continuous support and contributions

---

## 🪄 Author
**Hayu Yonatan**  
AI for Software Engineering — PLP Academy  
© 2025

---

## 📜 License
MIT License © 2025 Hayu Yonatan
