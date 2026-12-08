# syntax=docker/dockerfile:1

# --- Stage 1 : dépendances installées dans un venv -----------------------------
# L'image complète (compilateurs, en-têtes) ne sert qu'à construire : elle n'est pas livrée.
FROM python:3.12.16-trixie AS builder
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
RUN python -m venv /opt/venv
COPY requirements.txt /tmp/requirements.txt
RUN /opt/venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt

# --- Stage 2 : image finale minimale ------------------------------------------
FROM python:3.12.16-slim-trixie
# Correctifs de sécurité Debian publiés après la construction de l'image de base (Trivy : OpenSSL, zstd).
# Placé avant ARG APP_VERSION pour que ce layer reste en cache d'une version à l'autre.
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*
ARG APP_VERSION=1.0.0
ENV APP_VERSION=$APP_VERSION \
    PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
RUN groupadd --gid 10001 app \
    && useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin app
COPY --from=builder /opt/venv /opt/venv
COPY app.py .
# UID numérique : vérifiable par Kubernetes/Swarm sans lire /etc/passwd
USER 10001:10001
EXPOSE 8000
# curl n'existe pas dans l'image slim : healthcheck en Python (urlopen échoue si != 2xx)
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)"]
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--threads", "4", "--access-logfile", "-", "app:app"]
