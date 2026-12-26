FROM ghcr.io/lscr.io/linuxserver/webtop:arch-xfce
# System aktualisieren und Build-Abhängigkeiten installieren
RUN pacman -Syu --noconfirm && \
    pacman -S --needed --noconfirm \
    base-devel \
    git \
    vi \
    jdk-openjdk \
    unzip \
    webkit2gtk-4.1 \
    go \
    intellij-idea-community-edition \
    debugedit \
    fakeroot

# Eigenes Cache-Verzeichnis für Go erstellen
RUN mkdir -p /tmp/go-cache && \
    chown -R abc:abc /tmp/go-cache

# yay aus dem AUR installieren
RUN cd /tmp && \
    sudo -u abc git clone https://aur.archlinux.org/yay-git.git && \
    cd yay-git && \
    sudo -u abc env GOCACHE=/tmp/go-cache makepkg -si --noconfirm

# Weitere AUR-Pakete installieren
RUN sudo -u abc yay -S eclipse-jee duckdb-bin --noconfirm

# IntelliJ Autostart
RUN echo -e '[Desktop Entry]\nName=IntelliJ\nExec=idea' \
    >> /etc/xdg/autostart/intellij.desktop
