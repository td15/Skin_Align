# SkinGardenia + Skin Align

A full-stack skin condition analysis and herbal skincare assistant repository.
This project combines a core Python skin condition classifier, a React-based web application, a Node.js backend, a Python ML inference service, and a Groq-powered chatbot example.

## Repository overview

- `/Skin_Conditions/` — training dataset folders for skin condition image classification
- `/models/` — trained model artifacts and label files
- `/data_loader.py`, `/model_builder.py`, `/model_builder_v2.py` — training utilities
- `/train.py`, `/train_v2.py` — model training entrypoints
- `/predict.py` — local inference script for single images
- `/skin-herb-sanctuary-ai-main/` — full-stack web application
  - `/skin-herb-sanctuary-ai-main/src/` — React frontend and app services
  - `/skin-herb-sanctuary-ai-main/backend/` — Express backend and Python ML service integration
- `/skin-gardenia-chatbot/` — standalone Groq chatbot integration example

## What this repo includes

1. **Skin Condition Classifier**
   - Python/TensorFlow training pipeline
   - EfficientNetB3-based model architecture
   - Local inference and prediction scripts

2. **Web App Experience**
   - React frontend built with Vite
   - Node.js/Express backend API
   - Python ML service for image analysis on port `5001`

3. **Chatbot Integration**
   - Groq-based chatbot implementation in `skin-gardenia-chatbot`
   - Uses `VITE_GROQ_API_KEY` for the Groq API

## Project structure

```text
.
├── Skin_Conditions/                     # image dataset for classifier
├── models/                              # trained model artifacts
├── .gitignore
├── README.md                            # this file
├── requirements.txt                     # Python dependencies for training
├── data_loader.py                       # data loading & augmentation
├── model_builder.py                     # network architecture
├── model_builder_v2.py                  # alternate network architecture
├── train.py                             # training pipeline
├── train_v2.py                          # alternate training pipeline
├── predict.py                           # inference wrapper
├── class_names.json                     # classification labels
├── ml_service.log                       # ML service runtime log (ignored)
├── uploads/                             # generated runtime uploads (ignored)
├── skin-herb-sanctuary-ai-main/         # full-stack web app
│   ├── README.md                        # app-specific instructions
│   ├── package.json                     # frontend package manifest
│   ├── backend/                         # Express API server
│   │   ├── package.json
│   │   ├── requirements.txt
│   │   └── src/                         # server and ML integration code
│   └── src/                            # React frontend source
└── skin-gardenia-chatbot/               # standalone chatbot example
```

## Dependencies

### Python (core classifier)

Install with:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Key packages:
- `tensorflow`
- `numpy`
- `pandas`
- `scikit-learn`
- `Pillow`
- `matplotlib`
- `seaborn`

### Web app backend

```bash
cd skin-herb-sanctuary-ai-main/backend
npm install
```

Backend package highlights:
- `express`
- `axios`
- `cors`
- `multer`
- `dotenv`

### Frontend

```bash
cd skin-herb-sanctuary-ai-main
npm install
```

Frontend package highlights:
- `react`, `react-dom`
- `react-router-dom`
- `axios`
- `groq-sdk`
- `tailwindcss`

## How to run

### 1. Start the Python ML service

From the repo root:

```bash
source .venv/bin/activate
python skin-herb-sanctuary-ai-main/backend/src/ml_service.py 5001
```

This service powers the image analysis flow and must be running before the Node.js backend forwards requests.

### 2. Start the backend API

```bash
cd skin-herb-sanctuary-ai-main/backend
npm run dev
```

The backend listens on `http://localhost:3001` and forwards image analysis to the ML service on `http://localhost:5001`.

### 3. Start the frontend

```bash
cd skin-herb-sanctuary-ai-main
npm run dev
```

The React frontend runs on `http://localhost:8080` by default.

### 4. Configure the Groq key

Create or update `skin-herb-sanctuary-ai-main/.env` with:

```env
VITE_GROQ_API_KEY=your_groq_api_key_here
```

Then restart the frontend so Vite can reload the environment.

## Training and model files

The core classifier is trained from the dataset under `Skin_Conditions/`.

Training entrypoints:
- `python train.py`
- `python train_v2.py`

Prediction:
- `python predict.py path/to/image.jpg`

Model artifacts are stored in `models/`.

## Important notes

- `skin-herb-sanctuary-ai-main` was previously tracked as a nested git repository. For a clean GitHub push, this repo is now flattened into the main repository.
- `.gitignore` excludes runtime artifacts, secrets, and generated files such as `.env`, `uploads/`, `*.log`, `.venv/`, and `node_modules/`.
- If upload/push crashes in the GitHub UI, it is usually because of large files, too many untracked changes, or git submodule metadata. Command-line git is more reliable for push operations.

## Why the upload was crashing

The crash happened because this repository contained a nested Git repository (`skin-herb-sanctuary-ai-main`) and a large number of active runtime files.
GitHub web upload interfaces often fail in those situations. The clean solution is:

1. flatten the nested repo into normal tracked files
2. add a proper `.gitignore`
3. commit from the command line
4. push using `git push` instead of the GitHub file upload UI

## GitHub push workflow

To connect this folder to the new GitHub repo and push:

```bash
cd /Users/isa/Downloads/SkinGardenia-main\ copy
git remote add skin_align https://github.com/td15/Skin_Align.git
git add .
git commit -m "Prepare full SkinGardenia/Skin Align project for GitHub"
git push skin_align main
```

If the target repo does not exist, create it on GitHub first.

## Additional recommendations

- Keep secrets out of source control (`.env` files are ignored)
- Keep large model checkpoints in GitHub Releases or external storage if they exceed GitHub file size limits
- Use a clean working tree for production pushes

---

This README is designed to be the single source of truth for how to build, run, and maintain the project.
