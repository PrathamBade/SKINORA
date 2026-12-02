FROM python:3.10-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=7860

WORKDIR /app

# Install runtime dependencies (CPU-only PyTorch wheels keep image size compact)
COPY backend/requirements-deploy.txt /app/backend/requirements-deploy.txt
RUN pip install --no-cache-dir -r /app/backend/requirements-deploy.txt

# Copy backend source, metadata, and experiment evaluation artifacts
COPY backend /app/backend

# Create non-root user (UID 1000 required by Hugging Face Spaces)
RUN useradd -m -u 1000 user && chown -R user:user /app
USER user

WORKDIR /app/backend
EXPOSE 7860

CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-7860}"]
