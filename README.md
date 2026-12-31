<img src="docs/banner.svg" alt="JobNest: hybrid job and course recommendation API" width="100%">

JobNest recommends jobs to a user from their skills, location, experience and salary expectations, and suggests courses for their skills. It combines a text-similarity model with trained classifiers behind a FastAPI service.

## How a recommendation is scored

```mermaid
flowchart LR
    U[User profile] --> C["TF-IDF + cosine similarity<br/>shortlists similar jobs"]
    U --> M["Random Forest and Gradient Boosting<br/>estimate the fit"]
    C -->|weight 0.4| H[Hybrid score]
    M -->|weight 0.6| H
    H --> T[Top 10 jobs]
```

## Features

- Recommendations for a stored user, or for an anonymous profile in real time.
- New jobs, users and courses are added through the API without a restart. The TF-IDF matrix is updated incrementally and the additions are persisted to disk.
- Course suggestions from a user's skills.
- A keyword-based chat endpoint.
- Interactive API documentation at `/docs`.

## Run it

```bash
git clone https://github.com/yosrekh/jobnest.git
cd jobnest
python -m pip install -r requirements.txt
python train.py
python -m uvicorn app:app --port 8000
```

Or with Docker:

```bash
docker build -t jobnest .
docker run -p 7860:7860 jobnest
```

## Main endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Service status |
| `POST` | `/api/recommend` | Jobs for a stored user |
| `POST` | `/api/recommend/realtime` | Jobs for an anonymous profile |
| `GET` | `/api/jobs` | List jobs |
| `POST` | `/api/jobs/new` | Add a job |
| `GET` | `/api/user/search` | Search users |
| `POST` | `/api/users/new` | Add a user |
| `POST` | `/api/courses/recommend` | Courses for a set of skills |
| `POST` | `/api/chat` | Chat endpoint |

## Layout

```text
api/        FastAPI routes
models/     content model, classifiers, hybrid engine, saved artifacts
utils/      data loading, feature engineering, persistence
chatbot/    keyword-based assistant
data/       job interaction and course datasets
```

<p align="center"><sub>Built by <a href="https://youssry.com">Yousry Khaled</a> · <a href="https://github.com/yosrekh">GitHub</a> · <a href="https://www.linkedin.com/in/yosrekh">LinkedIn</a></sub></p>
