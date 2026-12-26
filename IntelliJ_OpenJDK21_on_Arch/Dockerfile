#c
FROM ghcr.io/lscr.io/linuxserver/webtop:arch-xfce
RUN pacman -Syu --noconfirm && \
    pacman -S --needed --noconfirm \
    git vi jdk-openjdk unzip webkit2gtk-4.1 go \
    intellij-idea-community-edition \
    debugedit fakeroot
RUN cd tmp && sudo -u abc git clone https://aur.archlinux.org/yay-git.git && cd yay-git && sudo -u abc makepkg -si --noconfirm
RUN sudo -u abc yay -S eclipse-jee duckdb-bin --noconfirm
RUN echo -e '[Desktop Entry]\nname=InteliJ\nExec=idea' >> /etc/xdg/autostart/intelij.desktop
