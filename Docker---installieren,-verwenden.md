# Einleitung - Definition Docker

Docker ist eine virtuelle Maschine mit der Betriebssystemumgebungen in Containern isoliert von einander und parallel laufen können. Eine Umgebung wird als Dockerimage gespeichert, von Docker ausgeführt und über IP-Adresse:Port erreichbar. Die Benutzung setzt minimale Kenntnisse in Bash vorraus.

# Docker installieren
## Docker, Docker Toolbox oder VM mit Docker?
[Genaue Erklärung findet man hier.](http://archive.is/nO2sP) Prinzipiell kann ich aber Docker Toolbox für Anfänger der Einfachheit halber empfehlen.

## Download 
[Docker Toolbox für Windows >=7](https://docs.docker.com/toolbox/toolbox_install_windows/)

[Docker für Windows 10 x64 Professional/Enterprise](https://store.docker.com/editions/community/docker-ce-desktop-windows)

[Docker Toolbox für ältere MacOs](https://docs.docker.com/toolbox/toolbox_install_mac/)

[Docker für neuere MacOs](https://docs.docker.com/toolbox/toolbox_install_mac/)

[Docker für Ubuntu Server](https://store.docker.com/editions/community/docker-ce-server-ubuntu)

[Docker für Debian Server](https://store.docker.com/editions/community/docker-ce-server-debian)


## Installation
Installationsmenü folgen, bei vollständiger Installation bleiben und Haken bei Oracle VM mit installieren setzen. Bei Sicherheitsnachfrage nach wegen Installation von Adaptern bestätigen.

# Docker verwenden
## Erste Start
Starte das "Docker Quickstartterminal". Es sollte bereits automatisch eine Verlinkung auf dem Desktop/Schreibtisch erstellt sein. Beim ersten Starten richtet sich Docker automatisch ein und setzt die IP auf 192.168.99.100. Unter dieser IP und dem Port spezifischen Port ist der Container erreichbar.

## Wichtige Befehle
Jeder Docker-Befehl in Bash beginnt mit 'docker' gefolgt vom Befhel.

docker run <image> = container von image erstellen und starten 
docker start <name|id> = container starten
docker stop <name|id> = container stoppen
docker ps = laufende container anzeigen
docker ps -a = alle container, laufende und gestoppte, anzeigen
docker rm <name|id> = container entfernen

docker --help = Erklärung aller möglichen Dockerbefehle

### Beispiel
  docker run tutum/hello-world -> erstellt und startet container
  docker ps                    -> zeigt container mit Port an
  Browser öffnen, in Adresszeile: 192.168.99.100:<abgelesener Port> eingeben
  docker stop <name|id>        -> stopt container
  docker rm <name|id>          -> entfernt container

## Weitere Hilfe, Erklärungen
[Dieses Video ist eine schnelle Erklärung zu Docker.](https://www.youtube.com/watch?v=pGYAg7TMmp0&t=1s)