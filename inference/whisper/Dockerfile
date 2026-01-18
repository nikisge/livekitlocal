# syntax=docker/dockerfile:1.5
# FIX für Hash Sum Mismatch auf macOS ARM64 (Docker Desktop)
ARG WHISPER_BASE=python:3.10-slim-bookworm
FROM ${WHISPER_BASE}

ENV PIP_DISABLE_PIP_VERSION_CHECK=1
ENV DEBIAN_FRONTEND=noninteractive

# FIX für Hash Sum Mismatch auf macOS ARM64 (Docker Desktop)
RUN echo 'Acquire::http::Pipeline-Depth "0";' > /etc/apt/apt.conf.d/99fixhash && \
    echo 'Acquire::http::No-Cache "true";' >> /etc/apt/apt.conf.d/99fixhash && \
    echo 'Acquire::BrokenProxy "true";' >> /etc/apt/apt.conf.d/99fixhash && \
    echo 'Acquire::Retries "3";' >> /etc/apt/apt.conf.d/99fixhash

RUN rm -rf /var/lib/apt/lists/* && apt-get clean && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

RUN --mount=type=cache,target=/root/.cache/pip \
    python3 -m pip install --upgrade pip setuptools wheel \
    && python3 -m pip install vox-box

WORKDIR /app

ENV DATA_DIR=/data

CMD ["sh", "-c", "vox-box start --huggingface-repo-id ${VOXBOX_HF_REPO_ID:-Systran/faster-whisper-small} --data-dir ${DATA_DIR} --device ${VOXBOX_DEVICE:-cpu}"]