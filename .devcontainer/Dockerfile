FROM ghcr.io/astral-sh/uv:python3.13-bookworm

#ARG DEFAULT_TZ=America/Chicago
#ENV DEFAULT_TZ=$DEFAULT_TZ
#ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && \
    apt upgrade -y && \
    rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://magic.modular.com | bash -

ENV MODULAR_HOME="/root/.modular"
ENV PATH="/root/.modular/bin:${PATH}"

ENV PYTHONBUFFERED=TRUE
ENV DEVCONTAINER=true
ENV UV_SYSTEM_PYTHON=1
