
FROM ghcr.io/lscr.io/linuxserver/webtop:arch-xfce

# Systempakete
RUN pacman -Syu --noconfirm --needed \
    git vi unzip webkit2gtk-4.1 go geany mypy \
    python-black python-pip python-yaml python-mysqlclient \
    python-pytz python-aiohttp htop firefox \
    base-devel debugedit fakeroot wget

# Locale
RUN echo 'LANG=de_DE.UTF-8' >> /etc/locale.conf && \
    echo 'de_DE.UTF-8 UTF-8' >> /etc/locale.gen && \
    locale-gen

ENV LANG=de_DE.UTF-8
ENV GOCACHE=/config/.cache/go-build

# Go-Cache vorbereiten
RUN mkdir -p /config/.cache/go-build && \
    chown -R abc:abc /config/.cache

# yay installieren
RUN cd /tmp && \
    sudo -u abc git clone https://aur.archlinux.org/yay-git.git && \
    cd yay-git && \
    sudo -u abc makepkg -si --noconfirm

# Aktuelle PyCharm-Version installieren
RUN mkdir -p /opt/pycharm && \
    wget -q https://download.jetbrains.com/python/pycharm.tar.gz \
    -O /tmp/pycharm.tar.gz && \
    tar -xzf /tmp/pycharm.tar.gz -C /opt/pycharm --strip-components=1 && \
    rm /tmp/pycharm.tar.gz && \
    ln -sf /opt/pycharm/bin/pycharm /usr/bin/pycharm

# PyCharm Desktop-Eintrag
RUN echo -e '[Desktop Entry]\nVersion=1.0\nType=Application\nName=PyCharm\nComment=Python IDE\nExec=/usr/bin/pycharm %f\nIcon=/opt/pycharm/bin/pycharm.png\nTerminal=false\nStartupNotify=true\nCategories=Development;IDE;Java;' \
    >> /etc/xdg/autostart/intelij.desktop

# PyCharm-Plugins installieren
RUN sudo -u abc pycharm installPlugins \
    me.lensvol.blackconnect \
    org.sonarlint.idea \
    com.codeium.intellij \
    com.leinardi.pycharm.mypy

# PyCharm-Konfiguration
RUN mkdir -p /config/.config/JetBrains/PyCharm2026.3/options && \
    cat > /config/.config/JetBrains/PyCharm2026.3/options/other.xml <<'EOF'
<application>
<component name="BlackConnectGlobalSettings" bindOnHostname="127.0.0.1" blackdBinaryPath="/usr/bin/blackd"/>
</application>
EOF

# Python-Pakete
RUN sudo -u abc pip install --user -U \
    'sqlalchemy[asyncio]>=2.0.29,<2.0.42' \
    asyncmy \
    'python-telegram-bot[all]' \
    --break-system-packages

# AUR-Pakete
RUN sudo -u abc yay -S --noconfirm \
    python-types-pyyaml \
    sqlacodegen

# Berechtigungen
RUN chown -R abc:abc /config/.config /config/.cache
