FROM python:3.12-slim

# Install uv
RUN pip install uv

WORKDIR /app

# Copy dependency files first for better Docker layer caching
COPY pyproject.toml uv.lock README.md ./

# Copy source code
COPY src/ ./src/

# Use a shell script to keep the container running
RUN echo '#!/bin/sh\nwhile true; do sleep 3600; done' > /app/keep_alive.sh \
    && chmod +x /app/keep_alive.sh

# Create non-root user and install dependencies as that user (matches backend Dockerfile)
RUN useradd -m -u 1001 appuser
RUN chown -R appuser:appuser /app
USER appuser

# Allow hatch-vcs to resolve version without git history
ARG VERSION=0.0.0
ENV SETUPTOOLS_SCM_PRETEND_VERSION=${VERSION}

# Install dependencies
RUN uv sync

CMD ["/app/keep_alive.sh"]