# Docker Containerization Project

A sample Python Flask application packaged with Docker and Docker Compose.

## Project Structure

```text
Docker-Containerization-Project/
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
└── README.md
```

## Endpoints

- `GET /` — Returns a JSON welcome message
- `GET /health` — Health check endpoint (`200 OK`)

## Run with Docker Compose

```bash
docker compose up --build
```

Then visit `http://localhost:5000` (or `http://localhost:5000/health`).

Stop the container:

```bash
docker compose down
```

## Run with Docker CLI

```bash
docker build -t flask-docker-app .
docker run -p 5000:5000 flask-docker-app
```

## Run Locally (without Docker)

```bash
python -m venv venv
pip install -r requirements.txt
python app.py
```
