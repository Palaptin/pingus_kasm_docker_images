
FROM ghcr.io/lscr.io/linuxserver/webtop:arch-xfce

# System aktualisieren und alle benötigten Pakete installieren
RUN pacman -Syu --noconfirm && \
    pacman -S --needed --noconfirm \
    base-devel \
    git \
    vi \
    unzip \
    webkit2gtk-4.1 \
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
    debugedit \
    fakeroot

# Deutsche Locale aktivieren
RUN echo 'LANG=de_DE.UTF-8' >> /etc/locale.conf && \
    echo 'de_DE.UTF-8 UTF-8' >> /etc/locale.gen && \
    locale-gen

# yay installieren
RUN cd /tmp && \
    sudo -u abc git clone https://aur.archlinux.org/yay-git.git && \
    cd yay-git && \
    sudo -u abc makepkg -si --noconfirm

# PyCharm Autostart
RUN echo -e '[Desktop Entry]\nVersion=1.0\nType=Application\nName=PyCharm Community Edition\nComment=Python IDE for Professional Developers\nExec=/usr/bin/pycharm %f\nIcon=pycharm\nTerminal=false\nStartupNotify=true\nStartupWMClass=jetbrains-pycharm-ce\nCategories=Development;IDE;' \
    >> /etc/xdg/autostart/pycharm.desktop

# PyCharm Plugins installieren
RUN sudo -u abc pycharm installPlugins \
    me.lensvol.blackconnect \
    org.sonarlint.idea \
    com.codeium.intellij \
    com.leinardi.pycharm.mypy

# BlackConnect konfigurieren
RUN mkdir -p /home/abc/.config/JetBrains/PyCharmCE2023.1/options && \
    echo -e '<application>\n<component name="BlackConnectGlobalSettings" bindOnHostname="127.0.0.1" blackdBinaryPath="/usr/sbin/blackd"/>\n</application>' \
    > /home/abc/.config/JetBrains/PyCharmCE2023.1/options/other.xml && \
    chown -R abc:abc /home/abc/.config

# Python-Pakete installieren
RUN sudo -u abc pip install -U \
    'sqlalchemy[asyncio]' \
    asyncmy \
    'python-telegram-bot[all]' \
    --break-system-packages

# Weitere AUR-Pakete installieren
RUN sudo -u abc yay -S \
    python-types-pyyaml \
    sqlacodegen \
    --noconfirm
