FROM python:3.15.3-alpine3.25@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b

ARG PIP_INDEX_URL=https://pypi.org/simple
ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=1000

RUN apk upgrade --no-cache \
    && apk add --no-cache git openssh-client sudo \
    && addgroup -g "$USER_GID" "$USERNAME" \
    && adduser -D -u "$USER_UID" -G "$USERNAME" -s /bin/sh "$USERNAME" \
    && echo "$USERNAME ALL=(root) NOPASSWD:ALL" > "/etc/sudoers.d/$USERNAME" \
    && chmod 0440 "/etc/sudoers.d/$USERNAME" \
    && echo 'export PATH="$HOME/.local/bin:$PATH"' > /etc/profile.d/00-local-bin.sh

COPY requirements.txt /tmp/devcontainer-requirements.txt
RUN python -m pip install --no-cache-dir --upgrade \
        --requirement /tmp/devcontainer-requirements.txt \
    && rm /tmp/devcontainer-requirements.txt

ENV PATH="/home/vscode/.local/bin:${PATH}"

USER vscode
