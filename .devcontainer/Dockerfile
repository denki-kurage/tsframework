# ベースイメージ
FROM ubuntu:latest

# ユーザー名などの定義
ARG USERNAME=kurage
ARG USER_UID=1000
ARG USER_GID=$USER_UID


# 1. 必要なツールのインストール (sudo, vim, git, curl, nodejs, npm)
# nodejsとnpmを最初から入れてしまいます
RUN apt update && apt install -y \
    sudo \
    vim \
    git \
    curl \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

# 2. 作業ディレクトリの設定
WORKDIR /var/www

# ユーザーの作成とsudo権限の付与
RUN usermod -l $USERNAME ubuntu && \
    groupmod -n $USERNAME ubuntu && \
    usermod -d /home/$USERNAME -m $USERNAME && \
    echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME && \
    chmod 0440 /etc/sudoers.d/$USERNAME

RUN chown -R $USERNAME:$USER_GID /var/www

# (任意) デフォルトユーザーをrootから変更しておく
USER $USERNAME

# コンテナ起動時にbashを立ち上げる
CMD ["bash"]

