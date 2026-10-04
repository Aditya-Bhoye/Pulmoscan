# PulmoScan

A web app classifies lung CT scans as normal, benign or malignant.
A ResNet-50 model in PyTorch makes the prediction.

## Features

- **Scan analysis.** Upload a CT scan and get a class, a confidence score and the probability of each class.
- **Risk level and advice.** Each result comes with a risk level and a recommendation.
- **PDF report.** Download a report of an analysis, with charts.
- **History.** Each user sees their past analyses.
- **Accounts.** Sign-up and login with Firebase Authentication. Scans go to Firebase Storage and results to Firestore.

## Model

- ResNet-50 backbone with a new classifier head: dropout, a 512-unit layer, ReLU, dropout, and 3 outputs.
- Input images are resized to 384 × 384 and normalized with ImageNet means.
- Classes: normal, benign, malignant.

The model file is not in this repository. The app downloads it on start from `MODEL_URL`.

## Project layout

| Path | What it holds |
|---|---|
| `app.py` | Flask server: pages, auth, prediction, reports, history |
| `backend_model.py` | The model class on its own |
| `frontend/` | Dashboard, login and sign-up pages |
| `render.yaml` | Deployment on Render |

## Run

You need Python 3.10.

```bash
pip install -r requirements.txt
python app.py
```

Set these environment variables first:

| Variable | Purpose |
|---|---|
| `MODEL_URL` | Where to download the model file |
| `MODEL_PATH` | Where to save it (default `lung_cancer_model.pth`) |
| `FIREBASE_ADMIN_JSON` | Firebase service account, as JSON |
| `SECRET_KEY` | Flask session key |

The app opens on port 5000. In production it runs under Gunicorn: `gunicorn app:app`.

## API

| Route | Method | Does |
|---|---|---|
| `/api/predict` | POST | Classifies an uploaded scan |
| `/api/generate-report` | POST | Builds a PDF report |
| `/api/user/history` | GET | Lists the user's analyses |
| `/api/health` | GET | Health check |

## Stack

Python · PyTorch · torchvision · Flask · Firebase · ReportLab · Gunicorn · Render

## Note

PulmoScan is a student project. It is not a medical device and does not replace a doctor's diagnosis.
