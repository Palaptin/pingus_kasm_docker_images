FROM archlinux:base-devel

ENV LANG=de_DE.UTF-8 \
    LC_ALL=de_DE.UTF-8 \
    HOME=/home/kasm-user \
    DISPLAY=:1 \
    VNC_PORT=6901 \
    NO_VNC_PORT=6901 \
    KASM_VNC_PATH=/ \
    KASM_RESTRICTED_FILE_CHOOSER=0 \
    PULSE_SERVER=unix:/tmp/pulse-socket

# --------------------------------------------------
# Systempakete (inkl. XFCE, Audio, SSL & Dev-Tools)
# --------------------------------------------------
RUN pacman -Syu --noconfirm && \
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
# Deutsche Locale & Self-Signed Fallback-Zertifikat
# --------------------------------------------------
RUN sed -i 's/#de_DE.UTF-8 UTF-8/de_DE.UTF-8 UTF-8/' /etc/locale.gen && \
    locale-gen && \
    echo 'LANG=de_DE.UTF-8' > /etc/locale.conf && \
    mkdir -p /etc/ssl/private /etc/ssl/certs && \
    openssl req -x509 -nodes -newkey rsa:2048 -days 3650 \
      -keyout /etc/ssl/private/kasmvnc.key \
      -out /etc/ssl/certs/kasmvnc.pem \
      -subj "/CN=localhost" && \
    chmod 644 /etc/ssl/certs/kasmvnc.pem && \
    chmod 640 /etc/ssl/private/kasmvnc.key

# --------------------------------------------------
# Kasm-User (UID 1000) & SSL-Gruppe
# --------------------------------------------------
RUN groupadd -r kasmvnc-cert && \
    chown root:kasmvnc-cert /etc/ssl/private/kasmvnc.key && \
    useradd -m -u 1000 -G kasmvnc-cert -s /bin/bash kasm-user && \
    echo "kasm-user ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/kasm-user && \
    mkdir -p \
      /tmp/go-cache \
      /home/kasm-user/.config \
      /home/kasm-user/.cache \
      /home/kasm-user/.local/share \
      /home/kasm-user/.local/bin \
      /home/kasm-user/.vnc && \
    chown -R kasm-user:kasm-user /tmp/go-cache /home/kasm-user

ENV GOCACHE=/tmp/go-cache

# --------------------------------------------------
# yay installieren & AUR-Pakete (inkl. KasmVNC)
# --------------------------------------------------
USER kasm-user
WORKDIR /tmp
RUN git clone https://aur.archlinux.org/yay-bin.git && \
    cd yay-bin && \
    makepkg -si --noconfirm && \
    cd /tmp && rm -rf yay-bin

RUN yay -S --noconfirm \
    kasmvncserver-bin \
    python-types-pyyaml \
    sqlacodegen && \
    yay -Scc --noconfirm

# --------------------------------------------------
# Python-Pakete (User-Ebene)
# --------------------------------------------------
ENV PATH="/home/kasm-user/.local/bin:$PATH"
RUN pip install --user --upgrade --break-system-packages \
    'sqlalchemy[asyncio]' \
    asyncmy \
    'python-telegram-bot[all]'

# --------------------------------------------------
# Autostart: PyCharm & blackd
# --------------------------------------------------
USER root
RUN mkdir -p /etc/xdg/autostart && \
    cat > /etc/xdg/autostart/pycharm.desktop <<'EOF'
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

RUN cat > /etc/xdg/autostart/blackd.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Black Daemon
Exec=/usr/bin/blackd --bind-host 127.0.0.1 --bind-port 45484
Terminal=false
EOF

# --------------------------------------------------
# XFCE-Session (DBus, Clipboard, Audio)
# --------------------------------------------------
USER kasm-user
WORKDIR /home/kasm-user

RUN printf '%s\n' \
    '#!/bin/sh' \
    'unset SESSION_MANAGER' \
    'unset DBUS_SESSION_BUS_ADDRESS' \
    'command -v pipewire >/dev/null 2>&1 && pipewire &' \
    'command -v wireplumber >/dev/null 2>&1 && wireplumber &' \
    'command -v pipewire-pulse >/dev/null 2>&1 && pipewire-pulse &' \
    'exec dbus-launch --exit-with-session startxfce4' \
    > /home/kasm-user/.vnc/xstartup && \
    chmod +x /home/kasm-user/.vnc/xstartup

# --------------------------------------------------
# PyCharm Plugins
# --------------------------------------------------
RUN HOME=/home/kasm-user \
    XDG_CONFIG_HOME=/home/kasm-user/.config \
    XDG_CACHE_HOME=/home/kasm-user/.cache \
    XDG_DATA_HOME=/home/kasm-user/.local/share \
    pycharm installPlugins \
    me.lensvol.blackconnect \
    org.sonarlint.idea \
    com.codeium.intellij \
    com.leinardi.pycharm.mypy

# PyCharm BlackConnect Konfiguration
RUN mkdir -p /home/kasm-user/.config/JetBrains/PyCharmCE2026.3/options && \
    printf '%s\n' \
    '<application>' \
    '  <component name="BlackConnectGlobalSettings" bindOnHostname="127.0.0.1" blackdBinaryPath="/usr/bin/blackd"/>' \
    '</application>' \
    > /home/kasm-user/.config/JetBrains/PyCharmCE2026.3/options/other.xml

# --------------------------------------------------
# Startup-Skript (KasmVNC + Full-Session-Parameter)
# --------------------------------------------------
USER root
RUN cat > /usr/local/bin/start-kasmvnc.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

VNC_PW="${VNC_PW:-password}"
mkdir -p "$HOME/.vnc"
printf '%s\n%s\n' "$VNC_PW" "$VNC_PW" | vncpasswd -u kasm-user -w -r 2>/dev/null || true

exec vncserver :1 \
  -fg \
  -websocketPort "${NO_VNC_PORT:-6901}" \
  -interface 0.0.0.0 \
  -sslOnly \
  -cert /etc/ssl/certs/kasmvnc.pem \
  -key /etc/ssl/private/kasmvnc.key \
  -select-de xfce
EOF
RUN chmod +x /usr/local/bin/start-kasmvnc.sh

USER kasm-user
EXPOSE 6901
CMD ["/usr/local/bin/start-kasmvnc.sh"]
