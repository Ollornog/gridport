# LibreOffice headless with python3-uno, for the fixtures and the acceptance of gridport (run.sh); never part of a
# program. LibreOffice comes from Debian 13 backports, the newest stable series a stable distribution carries, unpinned:
# backports keep only their newest version, and the version that made or accepted the files is recorded beside them
# (VERSION). The base image is pinned and moved by Dependabot.
FROM debian:trixie-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
RUN echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list && \
    apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends -t trixie-backports \
      libreoffice-calc-nogui python3-uno && \
    apt-get clean && rm -rf /var/lib/apt/lists/*
ENTRYPOINT ["python3", "-u", "/work/make.py"]
