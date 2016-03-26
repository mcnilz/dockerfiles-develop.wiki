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

## Images

Um Docker nutzen zu können, benötigt man Images, die man ausführen kann. Entweder zieht man sich fertige Images aus dem Internet oder erzeugt selbst welche. Die Hauptquelle für Images ist [hub.docker.com](https://hub.docker.com/explore/). Diese Registry ist in Docker vorkonfiguriert. Ein einfaches

    docker pull debian:jessie

zieht das neueste [Debian Jessie Image](https://hub.docker.com/_/debian/) von Docker Hub auf deinen Rechner oder Server. Mit

    docker images

kann man alle verfügbaren Images auflisten.

Das debian:jessie Image könnte man jetzt schon mit

    docker run --rm -ti debian:jessie /bin/bash

ausführen und eine Shell öffnen. Aber dazu später mehr. Jetzt geht es erstmal darum wie man eigene Images erzeugt.

## Wie werden Images erzeugt?

In der Regel werden Images skriptgesteuert durch ein "``Dockerfile``" erzeugt.

Ein Beispiel:

    FROM debian:jessie
    RUN apt-get update && apt-get install -y lolcat
    CMD zcat /usr/share/doc/apt/NEWS.Debian.gz | lolcat
