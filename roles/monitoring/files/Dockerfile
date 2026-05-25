FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y cron && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /var/log/monitoring

COPY scripts/ /usr/local/bin/
RUN chmod +x /usr/local/bin/*.sh

# Копіюємо файл в стандартну папку крона Linux
COPY crontab /etc/cron.d/monitoring-cron
RUN chmod 0644 /etc/cron.d/monitoring-cron

CMD ["cron", "-f"]
