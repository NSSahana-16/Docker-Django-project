### 1. Docker + Django Containerization
**Tech:** Docker, Docker Compose, Gunicorn, PostgreSQL, Redis, Nginx

Production-ready multi-stage Docker setup for a Django application with:
- Multi-stage builds for optimized image size
- PostgreSQL with health checks and secret management
- Redis caching layer
- Nginx reverse proxy for static files
- Non-root user execution for security
