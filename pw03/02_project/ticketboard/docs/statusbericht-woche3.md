# Statusbericht – Woche 3 (DL11)

Name: Huber Janis
Klasse: ina24aL

---

## Umgesetzte Arbeiten

- Hardcodierte Werte in `compose.yml` und `app/main.py` analysiert und identifiziert (Datenbankname, Benutzer, Passwort, Host, Port, vollständige `DATABASE_URL`).
- `.env` mit allen Konfigurationswerten erstellt (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`).
- `.gitignore` angelegt mit `.env`, `__pycache__/`, `*.pyc`, `.venv/`, damit Geheimnisse und Build-Artefakte nicht ins Repository gelangen.
- `.env.example` geprüft: Sie enthält alle nötigen Schlüssel ohne echtes Passwort und dient als Vorlage für neue Entwickler.
- `compose.yml` umgestellt: Sowohl der `db`-Service als auch die `DATABASE_URL` im `api`-Service nutzen jetzt ausschliesslich `${VARIABLE}`-Substitution aus `.env`.
- `app/main.py` angepasst: `DATABASE_URL = os.getenv("DATABASE_URL")` statt fest verdrahteter Verbindungs-String.
- Auflösung der Variablen mit `docker compose config` verifiziert – alle Platzhalter werden korrekt aus `.env` ersetzt.
- System mit `docker compose up --build` gestartet, alle Endpunkte (`/health`, `/db-check`, Adminer, Frontend) liefern erwartete Antworten.
- Neustart-Test (`docker compose down` + `docker compose up --build`) erfolgreich – `/db-check` antwortet weiterhin mit `{"db": "connected"}`.

---

## Aktueller Stand

- System ist mit einem einzigen Befehl (`docker compose up --build`) startbar.
- Es steht **kein Passwort** mehr im Code oder in `compose.yml`.
- `.env` liegt lokal vor und ist via `.gitignore` aus dem Repository ausgeschlossen.
- `.env.example` ist eingecheckt und dokumentiert die benötigten Variablen.
- Endpunkte:
  - `http://localhost:8000/health` → `{"status": "ok"}`
  - `http://localhost:8000/db-check` → `{"db": "connected"}`
  - `http://localhost:8080` → Adminer-Weboberfläche
  - `http://localhost:3000` → Frontend-Weboberfläche

---

## Offene Probleme / Herausforderungen

- Keine offenen Probleme. 

---

## Nächste Schritte

- `.dockerignore` ergänzen, um Build-Kontext zu verkleinern (`.env`, `.git`, `__pycache__`, `.venv` ausschliessen).

---

## Selbsteinschätzung (optional)

Die Aufgaben waren klar verständlich.
