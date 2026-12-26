FROM ghcr.io/linuxserver/baseimage-kasmvnc:arch-version-2025-07-12

# --------------------------------------------------
# Systempakete
# --------------------------------------------------

RUN pacman-key --init && \
    pacman-key --populate archlinux && \
    pacman -Sy --noconfirm archlinux-keyring && \
    pacman-key --populate archlinux && \
    pacman -Syu --noconfirm && \
    (pacman -Q pulseaudio >/dev/null 2>&1 && pacman -Rdd --noconfirm pulseaudio || true) && \
    pacman -S --needed --noconfirm \
    sudo \
    git \
    vim \
    unzip \
    wget \
    curl \
    openssl \
    webkit2gtk-4.1 \
    inetutils \
    go \
    geany \
    mypy \
    pycharm-community-edition \
    python-black \
    python-pip \
    python-yaml \
    python-mysqlclient \
    python-pytz \
    python-aiohttp \
    htop \
    firefox \
    xfce4 \
    xfce4-goodies \
    xfce4-terminal \
    xclip \
    xsel \
    pipewire \
    pipewire-pulse \
    wireplumber \
    pavucontrol \
    dbus \
    xorg-xauth \
    xorg-xinit \
    xterm \
    ttf-dejavu \
    noto-fonts \
    noto-fonts-emoji \
    && pacman -Scc --noconfirm

# --------------------------------------------------
# Deutsche Locale
# --------------------------------------------------

RUN echo 'LANG=de_DE.UTF-8' >> /etc/locale.conf && \
    echo 'de_DE.UTF-8 UTF-8' >> /etc/locale.gen && \
    locale-gen

# --------------------------------------------------
# Benutzerverzeichnisse und Berechtigungen
# --------------------------------------------------

RUN mkdir -p \
    /tmp/go-cache-abc \
    /config/.config \
    /config/.cache \
    /config/.local/share \
    /config/.local/bin && \
    chown -R abc:abc \
    /tmp/go-cache-abc \
    /config/.config \
    /config/.cache \
    /config/.local

ENV GOCACHE=/tmp/go-cache-abc

# --------------------------------------------------
# yay installieren
# --------------------------------------------------

RUN cd /tmp && \
    sudo -u abc git clone https://aur.archlinux.org/yay-git.git && \
    cd yay-git && \
    sudo -u abc env GOCACHE=/tmp/go-cache-abc makepkg -si --noconfirm

# --------------------------------------------------
# Desktop-Verknüpfung
# --------------------------------------------------

RUN mkdir -p /etc/xdg/autostart && \
    cat > /etc/xdg/autostart/intellij.desktop <<'EOF'
[Desktop Entry]
Version=1.0
Type=Application
Name=PyCharm Community Edition
Comment=Python IDE for Professional Developers
Exec=/usr/bin/pycharm %f
Icon=pycharm
Terminal=false
StartupNotify=true
StartupWMClass=jetbrains-pycharm-ce
Categories=Development;IDE;Java;
EOF

# --------------------------------------------------
# PyCharm Plugins installieren
# --------------------------------------------------

RUN sudo -u abc env \
    HOME=/config \
    XDG_CONFIG_HOME=/config/.config \
    XDG_CACHE_HOME=/config/.cache \
    XDG_DATA_HOME=/config/.local/share \
    pycharm installPlugins \
    me.lensvol.blackconnect \
    org.sonarlint.idea \
    com.codeium.intellij \
    com.leinardi.pycharm.mypy


RUN mkdir -p /config/.config/JetBrains/PyCharmCE2026.3/options && \
    printf '%s\n' \
    '<application>' \
    '  <component name="BlackConnectGlobalSettings" bindOnHostname="127.0.0.1" blackdBinaryPath="/usr/sbin/blackd"/>' \
    '</application>' \
    > /config/.config/JetBrains/PyCharmCE2026.3/options/other.xml && \
    chown -R abc:abc /config/.config/JetBrains/PyCharmCE2026.3

# --------------------------------------------------
# PyCharm BlackConnect Konfiguration
# --------------------------------------------------

RUN mkdir -p /config/.config/JetBrains && \
    chown -R abc:abc /config/.config/JetBrains

# --------------------------------------------------
# Python-Pakete
# --------------------------------------------------

RUN sudo -u abc env \
    HOME=/config \
    PATH=/config/.local/bin:$PATH \
    pip install --user --upgrade --break-system-packages \
    'sqlalchemy[asyncio]' \
    asyncmy \
    'python-telegram-bot[all]'

# --------------------------------------------------
# AUR Python-Pakete
# --------------------------------------------------

RUN sudo -u abc env \
    HOME=/config \
    GOCACHE=/tmp/go-cache-abc \
    yay -S --noconfirm \
    python-types-pyyaml \
    sqlacodegen
