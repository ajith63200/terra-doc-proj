# Terraform Docker Demo App

Simple Python Flask application for Terraform + Docker + EC2 demos.

## Endpoints
- `/` → Application info
- `/health` → Health check

## Run locally
```bash
docker build -t my-app:1.0 .
docker run -p 3000:3000 my-app:1.0

