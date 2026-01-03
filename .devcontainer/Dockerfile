FROM --platform=linux/amd64 ghcr.io/astral-sh/uv:python3.11-bookworm

#ARG DEFAULT_TZ=America/Chicago
#ENV DEFAULT_TZ=$DEFAULT_TZ
ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && \
    apt upgrade -y && \
    rm -rf /var/lib/apt/lists/*

RUN apt update && \
    apt install -y curl ca-certificates gnupg lsb-release && \
    update-ca-certificates && \
    rm -rf /var/lib/apt/lists/*

RUN uv pip install --system mojo \
    --index-url https://dl.modular.com/public/nightly/python/simple/ \
    --prerelease allow

## Mojo is installed via uv; no Modular magic PATH needed

# Install zsh and syntax highlighting plugin
RUN apt update && \
    apt install -y zsh git zsh-syntax-highlighting && \
    rm -rf /var/lib/apt/lists/*

# Install Oh My Zsh non-interactively and configure plugins/completion/highlighting
RUN git clone --depth=1 https://github.com/ohmyzsh/ohmyzsh.git /root/.oh-my-zsh && \
    cp /root/.oh-my-zsh/templates/zshrc.zsh-template /root/.zshrc && \
    sed -i 's/^plugins=.*/plugins=(git)/' /root/.zshrc && \
    printf "\n# Enable tab completion\n" >> /root/.zshrc && \
    printf "autoload -U compinit && compinit\n" >> /root/.zshrc && \
    printf "\n# Enable syntax highlighting\n" >> /root/.zshrc && \
    printf "source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh\n" >> /root/.zshrc

# Set default shell to zsh for root and environment
ENV SHELL=/usr/bin/zsh
RUN chsh -s /usr/bin/zsh root || true

ENV PYTHONBUFFERED=TRUE
ENV DEVCONTAINER=true
ENV UV_SYSTEM_PYTHON=1
