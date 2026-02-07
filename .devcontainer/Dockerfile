FROM mcr.microsoft.com/devcontainers/base:ubuntu

# Install core tools
RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        vim \
        tmux \
        curl \
        ca-certificates \
        gnupg \
    && rm -rf /var/lib/apt/lists/*

# Install GitHub CLI (gh)
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
    | dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg \
    && chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) \
        signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] \
        https://cli.github.com/packages stable main" \
        | tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
    && apt-get update \
    && apt-get install -y gh \
    && rm -rf /var/lib/apt/lists/*

USER vscode
WORKDIR /home/vscode

# Configure Git to ONLY use gh credential helper (blocks host interference)
RUN git config --global credential.helper '!gh auth git-credential' && \
    git config --global init.defaultBranch main && \
    git config --global user.name "Dev Container User" && \
    git config --global user.email "dev@example.com"

USER root
WORKDIR /workspaces/${LOCAL_WORKSPACE_FOLDER_NAME:-repo}

CMD ["/usr/bin/tmux", "new-session", "-A", "-s", "main"]

