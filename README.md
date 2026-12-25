<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:12233f,100:168e9a&height=170&section=header&text=Document%20Scanner&fontSize=48&fontColor=ffffff&animation=fadeIn" alt="Document Scanner project banner" />

### Computer vision scanning with a React interface and FastAPI service

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](backend/requirements.txt)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/UI-React%20%2B%20Vite-61DAFB?logo=react&logoColor=20232a)](frontend/package.json)

[Source repository](https://github.com/sohailahmed-bsrh/document-scanner-project) · [Portfolio](https://sohail.devsil.com) · [LinkedIn](https://www.linkedin.com/in/sohail-ahmed-devsil/)

</div>

## Overview

A local document-scanning application that detects page boundaries, corrects perspective, applies image-enhancement filters, keeps a scan history, and exports multi-page PDFs. The React client calls a FastAPI backend under the same `/api` path.

## Interface

<div align="center">
  <table>
    <tr>
      <td align="center"><strong>Scanner dashboard</strong><br /><img src="screenshots/Screenshot%202026-08-05%20150313.png" alt="Document scanner dashboard" width="420" /></td>
      <td align="center"><strong>Perspective correction</strong><br /><img src="screenshots/Screenshot%202026-08-05%20150447.png" alt="Manual document perspective correction" width="420" /></td>
    </tr>
    <tr>
      <td align="center"><strong>Scan history</strong><br /><img src="screenshots/Screenshot%202026-08-05%20150506.png" alt="Saved scan history" width="420" /></td>
      <td align="center"><strong>Document preview</strong><br /><img src="screenshots/Screenshot%202026-08-05%20150524.png" alt="Document preview and controls" width="420" /></td>
    </tr>
  </table>
</div>

## Features

- Automatic document-corner detection and perspective correction
- Manual corner adjustment in the browser
- Rotation and image enhancement options
- Scan history and sample images
- PDF export for selected scans

## Project structure

```text
backend/
  app.py                 FastAPI routes and application setup
  scanner.py             Scan pipeline orchestration
  utils/                 Detection, preprocessing, and enhancement helpers
  static/                Optional static page served at /
  data/                  Local scan inputs, outputs, and history
  tests/                 Backend checks
  requirements.txt
frontend/                React and Vite application
docs/                    Project notes
screenshots/             Interface references
README.md
.gitignore
```

## Run locally

Use Python 3.10+ and Node.js 20+.

Start the API in one terminal:

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Start the frontend in another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite serves the interface on port 3000 and proxies `/api` requests to `http://127.0.0.1:8000`. The health endpoint is `GET /api/health`.

## Data and privacy

Scans and history are stored under `backend/data/` during local use. Keep user scans and generated files out of Git. Configure a persistent private storage location before hosting the app for multiple users.

## Author

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="92" alt="Sohail Ahmed's GitHub avatar" />
  <br /><strong>Sohail Ahmed · AI Engineer and Data Scientist</strong><br />
  <a href="mailto:sohail.bsrh@gmail.com">Email</a> · <a href="https://sohail.devsil.com">Portfolio</a> · <a href="https://github.com/sohailahmed-bsrh">GitHub</a>
</div>
