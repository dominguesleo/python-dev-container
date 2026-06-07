# ─────────────────────────────────────────────────────────────────────────────
# Dev Container — Python
# Change the Python version here and keep pyproject.toml in sync:
#   python:3.11-slim  |  python:3.12-slim  |  python:3.13-slim
# ─────────────────────────────────────────────────────────────────────────────
FROM python:3.12-slim

# ─── Build arguments ──────────────────────────────────────────────────────────
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=${USER_UID}

# ─── System packages ──────────────────────────────────────────────────────────
RUN apt-get update && apt-get install -y --no-install-recommends \
        git \
        curl \
        wget \
        build-essential \
        ca-certificates \
        gnupg \
        openssh-client \
        procps \
        lsof \
        jq \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# ─── Non-root user ────────────────────────────────────────────────────────────
RUN groupadd --gid ${USER_GID} ${USERNAME} \
    && useradd --uid ${USER_UID} --gid ${USER_GID} -m ${USERNAME} -s /bin/bash \
    && apt-get update && apt-get install -y sudo \
    && echo "${USERNAME} ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} \
    && chmod 0440 /etc/sudoers.d/${USERNAME} \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# ─── uv — installed as a standalone binary from the official image ────────────
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

# ─── Working directory ────────────────────────────────────────────────────────
WORKDIR /workspace
RUN chown ${USERNAME}:${USERNAME} /workspace

USER ${USERNAME}

# ─── User PATH ────────────────────────────────────────────────────────────────
ENV PATH="/home/${USERNAME}/.local/bin:${PATH}"
