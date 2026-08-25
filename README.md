# GRÜNS Website

Zweisprachige statische Projektwebsite für **GRÜNS – Gemeinsame Richtlinien zur Überprüfung der ökologischen Nachhaltigkeit von Software**.

## Lokal ansehen

Die Seite hat keine Build-Abhängigkeiten. `index.html` kann direkt geöffnet oder über einen beliebigen statischen Webserver ausgeliefert werden.

## Docker

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml up --build
```

Danach ist die Website unter [http://localhost:8080](http://localhost:8080) erreichbar. Der Healthcheck steht unter `/healthz` bereit.

Die Seite wird unter `https://sustainability.green-coding.io` veröffentlicht. Für Assets werden ausschließlich relative Pfade verwendet, damit die Seite auch unter einem Unterpfad ausgeliefert werden kann.
