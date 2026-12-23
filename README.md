<div align="center">

# Lineage Engine

**Track and visualise how data flows through datasets, pipelines and transformation jobs.**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB) ![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-0db7ed?style=flat-square&logo=docker&logoColor=white) ![OpenLineage](https://img.shields.io/badge/OpenLineage-events-7B6CF6?style=flat-square)

</div>

## What it does

Lineage Engine collects lineage events from your pipelines, stores them as a graph, and lets you explore where data came from and what depends on it.

- **Interactive lineage graphs:** pipelines drawn as directed acyclic graphs (DAGs)
- **Column-level lineage:** trace column-to-column transformations to find where a value originates and what it affects
- **Upstream, downstream and impact queries** for any dataset
- **Run history** per job
- **Pipeline integration:** accepts OpenLineage events, so dbt and Apache Airflow can report into it

> Looking for point-in-time (`as_of`) lineage queries? That is [Kairos](https://github.com/ashwin-v-s/data-lineage-engine), a separate group project.

## How it fits together

```mermaid
flowchart LR
    S[dbt / Airflow] -->|OpenLineage events| I[FastAPI ingestion]
    I --> G[(Neo4j: lineage graph)]
    I --> P[(PostgreSQL: runs and config)]
    G --> A[FastAPI query API]
    P --> A
    A --> F[React dashboard]
```

## API

| Endpoint | Purpose |
|---|---|
| `POST /lineage/events`, `POST /api/v1/lineage` | Ingest OpenLineage events |
| `GET /upstream/{dataset}` | What a dataset is built from |
| `GET /downstream/{dataset}` | What is built from a dataset |
| `GET /impact/{dataset}` | What a change would affect |
| `GET /datasets` | List datasets |
| `GET /runs/{job}`, `GET /runs/global` | Run history |
| `GET /columns/{dataset}` | Columns of a dataset |
| `GET /column-upstream/{column}`, `GET /column-impact/{column}` | Column-level lineage and impact |

With the backend running, FastAPI's interactive docs are at `http://localhost:8000/docs`.

## Tech stack

- **Frontend:** React (Vite, Tailwind, React Flow)
- **Backend:** Python (FastAPI)
- **Databases:** Neo4j (graph data), PostgreSQL (relational logs and config)
- **Infrastructure:** Docker, Docker Compose, Apache Airflow

## Project structure

- `app/`: FastAPI backend
- `frontend/`: React web application
- `infra/`: Infrastructure initialization (e.g., Postgres scripts)
- `scripts/`: Testing and data simulation scripts
- `airflow_dags/`: Example Airflow DAGs for OpenLineage integration
- `docker-compose.yml`: Local infrastructure configuration

## Setup

### 1. Start infrastructure
Start Neo4j, Postgres, and Airflow containers using Docker Compose.

```bash
docker-compose up -d
```

### 2. Run the backend
Navigate to the project root, install dependencies, and start the FastAPI server.

```bash
pip install -r requirements.txt
cd app
uvicorn main:app --reload --port 8000
```
Ensure your `.env` file is properly configured. Use your own passwords and never commit real credentials.

### 3. Run the frontend
In a separate terminal, install node modules and start the development server.

```bash
cd frontend
npm install
npm run dev
```

### 4. Open the app
Open `http://localhost:5173` in your browser.
You can run `python run_live_demo.py` to seed sample pipelines and data into the Neo4j graph for testing.

## Testing

Run tests located in the `scripts/` directory:

```bash
python scripts/test_stage10.py
```

## Documentation

Refer to `implementation_plan.md` for information on ongoing features and architecture planning.
