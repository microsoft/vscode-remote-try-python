# syntax=docker/dockerfile:1
FROM python:3.15.3-alpine3.25@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b

RUN apk upgrade --no-cache \
    && apk add --no-cache bash git libgcc libstdc++ openssh-client sudo \
    && addgroup -g 1000 vscode \
    && adduser -D -u 1000 -G vscode -s /bin/bash vscode \
    && echo "vscode ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/vscode \
    && chmod 0440 /etc/sudoers.d/vscode \
    && echo 'export PATH="$HOME/.local/bin:$PATH"' > /etc/profile.d/00-local-bin.sh

COPY requirements.txt /tmp/devcontainer-requirements.txt
RUN --mount=type=secret,id=pip_index_url,required=false \
    if [ -s /run/secrets/pip_index_url ]; then \
        export PIP_INDEX_URL="$(cat /run/secrets/pip_index_url)"; \
    fi \
    && python -m pip install --no-cache-dir --upgrade \
        --requirement /tmp/devcontainer-requirements.txt \
    && rm /tmp/devcontainer-requirements.txt

ENV PATH="/home/vscode/.local/bin:${PATH}"

USER vscode
