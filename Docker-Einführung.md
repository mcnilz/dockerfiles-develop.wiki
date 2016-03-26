# Einführung in Docker und Praxistipps von Martin Schnabel

## Einleitung

TODO: VM vs Prozesse

## Installation

Skript von [https://get.docker.com/](https://get.docker.com/) ausführen:

    curl -sSL https://get.docker.com/ | sh

Docker wird über den Paketmanager deiner Distribution installiert und als Dienst eingerichtet. Den Hinweis des Skripts sich der Docker-Gruppe hinzuzufügen sollte man befolgen.

Wenn Docker korrekt installiert ist, sollte

    docker info

ein paar Informationen ausgeben. Stehen am Ende Warnings wie

    WARNING: No memory limit support
    WARNING: No swap limit support

fehlen ein paar Kernelfunktionen für spezielle Features. Dies kann man ignorieren oder sich drum kümmern. Fehlenden memory und swap limit support kann man bei debian/ubuntu durch Hinzufügen oder Erweitern der ``GRUB_CMDLINE_LINUX`` in der ``/etc/default/grub`` erreichen:

    GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"

Anschließend

    sudo update-grub2

ausführen und neustarten. Die Funktion ist oft nicht per Default aktiviert, weil sie ein wenig Performance kostet.