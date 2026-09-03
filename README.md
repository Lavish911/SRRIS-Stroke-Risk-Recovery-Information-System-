# SRRIS — Stroke Risk & Recovery Intelligence System

> An AI/ML research and engineering project for stroke risk assessment, recovery prediction, medical-image analysis, clinical document extraction, ECG processing, and causal what-if analysis.

SRRIS is a full-stack decision-support prototype that combines machine learning pipelines with a Next.js dashboard and FastAPI backend. The project explores how multiple AI modalities can be brought together into a single workflow for structured patient-level insights.

**Important:** SRRIS is a research/portfolio project and is **not a medical device or a substitute for professional clinical judgment**. Model outputs should not be used to make real-world medical decisions.

## ✨ What It Does

- **Stroke risk assessment** using ensemble machine-learning models.
- **Recovery prediction** with survival-analysis techniques and 90-day outcome estimates.
- **Causal what-if analysis** using DoWhy to explore how modifiable factors can affect predicted outcomes.
- **MRI/CT image analysis** with deep-learning vision models for stroke-related lesion classification.
- **ECG processing** for waveform extraction and rhythm-related analysis.
- **Clinical document OCR/NLP** for extracting structured information from medical documents.
- **Patient dashboard** for bringing predictions and extracted information into a unified interface.
- **Authentication and protected data operations** for the application workflow.
- **Containerized development** with Docker and Docker Compose support.

## 🧠 AI / ML Pipeline

SRRIS brings several ML approaches together rather than relying on a single model:

| Area | Technologies / Approach |
| --- | --- |
| Risk prediction | Scikit-learn, XGBoost, LightGBM, CatBoost |
| Explainability | SHAP |
| Recovery prediction | Scikit-survival |
| Causal inference | DoWhy |
| Deep learning | PyTorch, TensorFlow, Keras |
| Computer vision | VGG19/DenseNet-style CNN pipelines, OpenCV |
| OCR / NLP | EasyOCR, Transformers, document parsing |
| ECG / signals | NeuroKit2 |
| Data processing | NumPy, Pandas, SciPy |

The backend dependency set reflects the project's broader experimentation across tabular ML, survival analysis, causal inference, computer vision, NLP/OCR, and signal processing. fileciteturn66file0L2-L5

## 🖥️ Application Architecture

```mermaid
graph TD
    UI[Next.js + React Dashboard]
    API[FastAPI Backend]
    ML[ML / AI Pipelines]
    DB[(SQL Database)]
    FILES[Uploaded Documents & Images]

    UI -->|REST API| API
    API --> ML
    API --> DB
    API --> FILES
    ML --> DB
```

### Frontend

The frontend is built with **Next.js and React**, with Three.js tooling, GSAP animations, Recharts visualizations, Axios-based API communication, and Tailwind CSS support. fileciteturn67file0L2-L5

### Backend

The backend uses **FastAPI** with Uvicorn, Pydantic, SQLAlchemy, authentication libraries, rate limiting, machine-learning libraries, computer-vision tooling, OCR/NLP packages, and Google AI integration. fileciteturn66file0L2-L5

## 📸 Interface Preview

The repository includes interface screenshots under `docs/images/`, covering the main portal, patient directory, patient profile/dashboard, and recovery intelligence workflow.

| Clinical Portal | Patient Directory |
| --- | --- |
| ![Clinical Portal](docs/images/01_login.png) | ![Patient Directory](docs/images/02_directory.png) |

| Patient Dashboard | Recovery Intelligence |
| --- | --- |
| ![Patient Dashboard](docs/images/03_patient_profile.png) | ![Recovery Intelligence](docs/images/04_recovery_intelligence.png) |

## 🏗️ Key Engineering Areas

### 1. Risk & Recovery Modeling

Multiple supervised-learning approaches are used to investigate stroke risk and recovery outcomes. Survival-analysis models extend the system beyond a simple classification result by modeling predicted recovery trajectories.

### 2. Causal AI Sandbox

The DoWhy-based sandbox provides an experimental **what-if** workflow. Users can alter selected modifiable variables and inspect how those changes affect the model's estimated outcome.

This is intended as a demonstration of causal-inference concepts, not as validated treatment guidance.

### 3. Medical Image Analysis

Computer-vision pipelines process CT/MRI-style medical images and investigate lesion classification using deep-learning models and image-processing tools.

### 4. OCR + NLP

The document pipeline combines OCR and NLP tooling to convert unstructured clinical documents into structured information that can be displayed in the application.

### 5. ECG Processing

Signal-processing workflows use NeuroKit2 and related Python tooling to work with ECG data and investigate rhythm-related features.

## 🛠️ Tech Stack

**Frontend**

- Next.js
- React
- Tailwind CSS
- Three.js / React Three Fiber
- GSAP
- Recharts
- Axios

**Backend**

- Python
- FastAPI
- Uvicorn
- Pydantic
- SQLAlchemy
- JWT/authentication tooling
- SlowAPI

**AI / Data**

- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- SHAP
- Scikit-survival
- DoWhy
- PyTorch
- TensorFlow / Keras
- Transformers
- EasyOCR
- OpenCV
- NeuroKit2
- Pandas / NumPy / SciPy

**Infrastructure**

- Docker
- Docker Compose
- Environment-based configuration

## 📁 Repository Structure

```text
SRRIS-Stroke-Risk-Recovery-Information-System-/
├── backend/
│   ├── app/
│   ├── scripts/
│   ├── tests/
│   ├── requirements.txt
│   └── ...
├── frontend/
│   ├── app/
│   ├── components/
│   ├── public/
│   ├── package.json
│   └── ...
├── docs/
│   └── images/
├── .env.example
├── backend.Dockerfile
├── frontend.Dockerfile
├── docker-compose.yml
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.11
- Node.js 18+
- npm
- Docker / Docker Compose (optional)

### Backend

```bash
cd backend
python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a local `.env` from `.env.example` and configure the required environment variables.

Start the API:

```bash
python run.py
```

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The development frontend runs on the local Next.js development server.

### Docker

The repository also includes separate frontend/backend Dockerfiles and a `docker-compose.yml` for containerized development.

## 🔐 Configuration & Security

- Keep secrets in local environment variables; never commit real API keys or credentials.
- Use `.env.example` as the configuration template.
- Authentication and authorization should be reviewed before any real deployment.
- Do not use generated predictions as medical advice or clinical decisions.
- Any deployment handling real patient information would require appropriate security, privacy, regulatory, and clinical validation beyond this project.

## 🧪 Testing

The project includes backend and frontend testing infrastructure. Before submitting changes, run the relevant test commands defined by the current backend/frontend setup.

## 🎯 Why I Built It

SRRIS was built to explore a difficult engineering problem: **how can different AI systems—tabular ML, computer vision, NLP/OCR, signal processing, survival analysis, and causal inference—work together inside one usable application?**

The project demonstrates my interest in building AI systems beyond isolated notebooks: connecting models to APIs, application logic, data storage, visualization, authentication, and a user-facing interface.

## 👨‍💻 Contributors

SRRIS was developed collaboratively. Lavish Rahangdale contributed as part of the project team.

## 📌 Project Status

SRRIS is an experimental/research-oriented portfolio project. The repository contains multiple AI/ML modules and application infrastructure, and individual models may require local datasets, trained weights, system dependencies, or additional configuration to reproduce every workflow.
