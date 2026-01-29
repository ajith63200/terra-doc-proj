# Terraform Docker Demo App

Simple Python Flask app for Terraform + Docker + EC2 demos.

## Endpoints
- `/` → app info
- `/health` → health check

## Local run
```bash
docker build -t my-app:1.0 .
docker run -p 3000:3000 my-app:1.0

