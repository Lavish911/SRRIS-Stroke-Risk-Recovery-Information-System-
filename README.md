# SRRIS — Stroke Risk & Recovery Intelligence System

SRRIS is a research prototype for exploring stroke risk and recovery models with synthetic patient records. A Next.js dashboard brings together document extraction, model estimates and a 90-day recovery view. FastAPI connects the dashboard to Python services and a local SQLite database.

**[Explore the API](backend/app/main.py)** · [Review the models](#models-and-reproducibility) · [Run locally](#run-locally) · [Project team](#project-team)

> **Research use only**  
> Use synthetic records and sample documents. The outputs are experimental and must never guide diagnosis, treatment or other clinical decisions. Keep real patient information out of this prototype.

## Walk through a record

| 1. Sign in | 2. Find a synthetic record |
| --- | --- |
| ![SRRIS sign-in screen](docs/images/01_login.png) | ![Patient directory and search controls](docs/images/02_directory.png) |
| **3. Review the patient timeline** | **4. Explore the recovery view** |
| ![Patient profile with summary and timeline](docs/images/03_patient_profile.png) | ![Recovery dashboard with trajectory chart](docs/images/04_recovery_intelligence.png) |

Start in the [directory](frontend/src/app/directory/page.tsx) and open a record. The dashboard brings stored observations, extracted fields and model estimates into one view. Each has a different source, so a useful first check is to compare a parsed lab value with the original sample document.

## From a document to a chart

| Step | Implementation |
| --- | --- |
| Ingest a sample | The [upload route](backend/app/api/endpoints/documents.py) accepts PDF, JPEG, PNG and TIFF files and schedules background processing. The document category determines which parser runs. |
| Extract fields | Lab reports use embedded PDF text when available, then EasyOCR when needed. The [lab parser](backend/app/services/lab_parser.py) turns text into rows. [Handwritten notes](backend/app/services/doctor_notes_ocr.py) use a separate TrOCR path with an EasyOCR fallback. |
| Estimate risk | The [analysis endpoint](backend/app/api/endpoints/predict.py) passes structured features to the [AI engine](backend/app/services/ai_engine.py). The [diagnostic module](backend/app/services/diagnostic_engine.py) includes XGBoost inference and SHAP explanations. |
| Chart recovery | The [recovery service](backend/app/services/recovery_engine.py) builds a 90-day trajectory. The [recovery routes](backend/app/api/endpoints/recovery.py) expose the analysis, trajectory and scenario comparison. |
| Explore other inputs | Separate routes handle [radiology images](backend/app/api/endpoints/radiology.py) and [ECG scans](backend/app/api/endpoints/ecg.py). Both depend on additional model and processing resources. |

### What the scenario comparison measures

`POST /api/v1/patients/{uid}/recovery/simulate` runs the recovery calculation twice. It first uses the baseline record, then repeats the calculation with selected inputs changed. The response includes differences between the two estimates. The route rejects changes to fixed fields such as age.

A difference between two model outputs cannot establish a treatment effect. DoWhy appears in the [dependencies](backend/requirements.txt). The active simulation route reruns the recovery model. The separate [causality](backend/app/api/endpoints/causality.py) and [survival](backend/app/api/endpoints/survival.py) routers are outside the current [FastAPI route list](backend/app/main.py).

## Models and reproducibility

The repository includes [some model files](backend/app/models/stroke_consensus/) and [feature-set experiments](backend/models/featureset_multimodels/). A fresh clone lacks several trained artifacts referenced by the services.

- **Tabular and recovery models** — The loaders look for files such as `srris_medical_v2.pkl`, `survival_rsf_model.pkl` and `recovery_outcome_model.pkl`. Some paths have fallbacks. A successful API startup alone cannot confirm that a particular model loaded.
- **Vision** — The [radiology service](backend/app/services/radiology_service.py) defines VGG19 and DenseNet121 architectures. The loader checks for `vgg_unfrozen.weights.h5`. Base image weights alone do not reproduce the trained classifier.
- **OCR** — The first use of handwriting recognition can download model files. Keep model downloads and local disk space in mind before running a full document workflow.

After signing in, call `GET /health/models` to check the two recovery model bundles. This endpoint covers the recovery outcome and secondary random forest models only.

## Run locally

Use Python 3.11 and Node.js 22.12+ with npm. The Python dependencies include TensorFlow, PyTorch and scikit-survival. The commands below use a POSIX shell.

```sh
git clone https://github.com/Lavish911/SRRIS-Stroke-Risk-Recovery-Information-System-.git srris
cd srris/backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1`. Set a unique `JWT_SECRET_KEY` in `backend/.env` before starting the API. Configure `GOOGLE_API_KEY` only for features that call Gemini. Keep both keys out of source control.

For a fresh local database, run the [seed script](backend/app/db/seed_scientific_data.py) once. It creates local demo accounts and generates 500 synthetic records. Use its demo account settings for local sign-in.

```sh
python -m app.db.seed_scientific_data
python run.py
```

Check `http://127.0.0.1:8080/docs` for the registered endpoints. Start the frontend from the repository root in a second terminal.

```sh
cd frontend
npm ci
npm run dev
```

Open `http://localhost:3000`. [Next.js rewrites](frontend/next.config.ts) forward `/api` and `/uploads` to `127.0.0.1:8080`. The [Compose configuration](docker-compose.yml) uses port 8000 and a separate backend container. For container development, adjust the proxy destination to the backend service before building the frontend.

## Check the setup

- **API** — With the seeded API running, run `python tests/test_api.py` from `backend/` in the virtual environment. This [smoke script](backend/tests/test_api.py) makes HTTP requests to a running local server and requires the Python `requests` package.
- **Dashboard** — Run `npm run lint` from `frontend/`. The [login component test](frontend/src/app/__tests__/LoginPage.test.tsx) uses Vitest and a DOM environment. The [package scripts](frontend/package.json) do not define `npm test`.

## Project team

Lavish Rahangdale contributed to SRRIS as part of a team. This repository is a fork of the [collaborative project hosted by OmNinave](https://github.com/OmNinave/SRRIS-Stroke-Risk-Recovery-Information-System-).
