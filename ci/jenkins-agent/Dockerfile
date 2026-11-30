FROM jenkins/inbound-agent:3396.ve02b_5cde31b_2-4-jdk21

USER root

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-venv \
    python3-pip \
    nodejs \
    npm \
    docker-cli \
    git \
    curl \
    ca-certificates \
    && command -v docker \
    && docker --version \
    && rm -rf /var/lib/apt/lists/*

# Install Docker Compose CLI plugin
ARG DOCKER_COMPOSE_VERSION=v5.8.1

RUN mkdir -p /usr/local/lib/docker/cli-plugins \
    && curl -fSL \
       "https://github.com/docker/compose/releases/download/${DOCKER_COMPOSE_VERSION}/docker-compose-linux-x86_64" \
       -o /usr/local/lib/docker/cli-plugins/docker-compose \
    && chmod +x /usr/local/lib/docker/cli-plugins/docker-compose \
    && docker compose version

# Match the Docker socket group GID
RUN if getent group docker >/dev/null; then \
        groupmod -g 112 docker; \
    else \
        groupadd -g 112 docker; \
    fi \
    && usermod -aG docker jenkins

USER jenkins
