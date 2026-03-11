FROM mcr.microsoft.com/devcontainers/python:1-3.12-bullseye

# Set timezone
ENV TZ=UTC

# Install system dependencies
RUN apt-get update && \
    apt-get install -y procps && \
    rm -rf /var/lib/apt/lists/*

# Install uv for fast Python package management
RUN pip install uv

COPY .bash_aliases /home/vscode/.bash_aliases

# Configure a nice terminal prompt and setup git hooks
RUN echo 'parse_git_branch() {' >> /home/vscode/.bashrc && \
    echo '     branch=$(git branch 2> /dev/null | sed -e "/^[^*]/d" -e "s/* \(.*\)/ (\1)/")' >> /home/vscode/.bashrc && \
    echo '     if [ ! -z "$branch" ]; then' >> /home/vscode/.bashrc && \
    echo '          echo "$branch"' >> /home/vscode/.bashrc && \
    echo '     fi' >> /home/vscode/.bashrc && \
    echo '}' >> /home/vscode/.bashrc && \
    echo 'export PS1="\[\033[32m\]\w\[\033[33m\]\$(parse_git_branch)\[\033[00m\] \n$ "' >> /home/vscode/.bashrc && \
    echo 'git config core.hooksPath /workspace/.devcontainer/.githooks' >> /home/vscode/.bashrc && \
    chown vscode:vscode /home/vscode/.bash_aliases /home/vscode/.bashrc

USER vscode
