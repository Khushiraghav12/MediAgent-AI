# MediAgent AI – Agentic AI for Multimodal Medical Diagnosis

MediAgent AI is an academic healthcare research project that combines chest X-ray analysis, diabetes risk estimation, specialized AI agents, explainability, and triage-oriented reporting in one Streamlit application.

## 🚀 Live Demo

**Live Application:**  
https://mediagent-nfumt38ewcnjtwdukcr3pm.streamlit.app/

**GitHub Repository:**  
https://github.com/Khushiraghav12/MediAgent-AI

## What This Project Does

- Analyzes chest X-ray images for pneumonia-oriented screening.
- Estimates diabetes risk using structured clinical measurements.
- Coordinates multiple specialized AI agents through an orchestrator.
- Performs suspicious-region localization and severity estimation.
- Combines imaging and clinical evidence using multimodal fusion.
- Estimates uncertainty and generates triage-oriented reports.
- Provides explainability context through heatmap visualization.

## Core Architecture

| File / Folder | Description |
|---|---|
| `app.py` | Streamlit application and user interface |
| `Agents/case_orchestrator.py` | Coordinates the complete AI workflow |
| `Agents/diagnosis_agent.py` | Chest X-ray analysis |
| `Agents/localization_agent.py` | Suspicious-region localization |
| `Agents/severity_agent.py` | Severity estimation |
| `Agents/risk_agent.py` | Diabetes risk estimation |
| `Agents/fusion_agent.py` | Multimodal evidence fusion |
| `Agents/uncertainty_agent.py` | Uncertainty estimation |
| `Agents/doctor_agent.py` | Triage guidance |
| `Agents/report_agent.py` | Structured report generation |
| `utils/explainability.py` | Heatmap generation and explainability |
| `models/` | Trained model artifacts |

## Technologies Used

- Python
- Streamlit
- Machine Learning
- Artificial Intelligence
- Image Processing
- Multimodal AI
- GitHub

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Khushiraghav12/MediAgent-AI.git
cd MediAgent-AI
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

Open the local application at:

```text
http://localhost:8501
```

## Streamlit Deployment

The application is deployed using Streamlit Community Cloud.

Deployment configuration:

- **Repository:** `Khushiraghav12/MediAgent-AI`
- **Branch:** `main`
- **Main file:** `app.py`
- **Deployment platform:** Streamlit Community Cloud

## Project Workflow

1. Patient information and clinical notes are entered.
2. A chest X-ray image is uploaded.
3. Clinical measurements are provided.
4. Specialized agents analyze the available information.
5. Imaging and clinical evidence are combined.
6. Uncertainty estimation and triage guidance are generated.
7. A structured result and explainability information are displayed.

## Disclaimer

MediAgent AI is developed strictly for academic, educational, research, and demonstration purposes. It is an experimental research prototype and is not a clinically validated medical device. It must not be used as a substitute for professional medical advice, diagnosis, or treatment.
