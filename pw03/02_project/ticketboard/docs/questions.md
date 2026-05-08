# Fragen – Konfiguration und Umgebungsvariablen (DL11)

Name: Huber Janis
Klasse: ina24aL

---

## 1. Konfiguration

Welche Werte waren ursprünglich hardcoded in `compose.yml` und `app/main.py`?

Antwort:
In `compose.yml` waren der Datenbankname (`ticketdb`), der Datenbankbenutzer (`ticketuser`), das Datenbankpasswort (`secret`) sowie die vollständige Verbindungszeichenfolge `postgresql://ticketuser:secret@db:5432/ticketdb` als feste Strings eingetragen. In `app/main.py` stand exakt dieselbe `DATABASE_URL` als Konstante im Code. Damit waren Host (`db`), Port (`5432`), Benutzer, Passwort und Datenbankname doppelt fest verdrahtet.

---

Warum ist es ein Problem, Passwörter direkt in `compose.yml` einzutragen?

Antwort:
`compose.yml` wird typischerweise mit ins Git-Repository eingecheckt. Sobald das Passwort einmal committet wurde, bleibt es **dauerhaft** in der Git-History sichtbar, auch wenn man es später aus der Datei löscht. Jeder mit Lesezugriff auf das Repository (Kollegen, Forks, gehackte Accounts, öffentliche GitHub-Repos) kann das Passwort lesen. Zusätzlich ist die Datei nicht umgebungsspezifisch: Dev, Test und Prod brauchen unterschiedliche Geheimnisse, die nicht in derselben Datei stehen sollen.

---

Was ist der Unterschied zwischen `.env` und `.env.example`?

Antwort:
`.env` enthält die **echten** Konfigurationswerte (inkl. Passwörter) und ist nur lokal vorhanden – sie wird via `.gitignore` aus dem Repository ausgeschlossen. `.env.example` ist eine Vorlage mit denselben Schlüsseln, aber ohne echte Geheimnisse (Platzhalter wie `changeme`). `.env.example` wird ins Git eingecheckt und zeigt anderen Entwicklern, welche Variablen sie in ihrer eigenen `.env` setzen müssen.

---

Warum muss `.env` in `.gitignore` eingetragen sein?

Antwort:
Damit die Datei nicht versehentlich committet wird. Würde sie in die Git-History gelangen, wären die enthaltenen Passwörter in jedem Klon, jedem Fork und jedem CI-Log dauerhaft lesbar – auch nach späterem Löschen. Mit `.env` in `.gitignore` ignoriert Git die Datei zuverlässig.

---

## 2. Variablen in Compose

Wie referenziert man eine Variable aus `.env` in `compose.yml`?

Antwort:
Mit der Syntax `${VARIABLE_NAME}`. Docker Compose liest die Datei `.env` im selben Ordner wie `compose.yml` automatisch und substituiert beim Start jede `${...}`-Referenz durch den entsprechenden Wert. Beispiel: `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}`.

---

Was passiert, wenn eine Variable in `.env` fehlt, aber in `compose.yml` verwendet wird?

Antwort:
Compose ersetzt die Variable durch einen leeren String und gibt eine **Warnung** aus (`The "X" variable is not set. Defaulting to a blank string.`). Der Container startet dann mit einem leeren Wert, was meist zu Folgefehlern führt (z.B. fehlgeschlagene DB-Verbindung). Mit der Syntax `${VAR:?Fehlermeldung}` kann man den Start hart abbrechen lassen, wenn die Variable fehlt.

---

Was zeigt der Befehl `docker compose config`? Wann ist er nützlich?

Antwort:
`docker compose config` rendert die finale, **aufgelöste** Compose-Konfiguration: Alle `${VARIABLE}`-Referenzen sind durch ihre echten Werte ersetzt, Defaults eingesetzt, mehrere Compose-Dateien zusammengeführt. Nützlich ist er zum Debuggen: man sieht, welche Werte Compose tatsächlich verwenden würde, bevor Container gestartet werden – ideal um Tippfehler in Variablennamen oder fehlende Werte zu erkennen.

---

## 3. Dockerfile und Build

Warum wird `requirements.txt` in einem eigenen `COPY`-Schritt vor dem App-Code kopiert?

Antwort:
Wegen des **Layer-Cachings** in Docker. Jeder Befehl im Dockerfile erzeugt einen Layer, der nur neu gebaut wird, wenn sich die zugrundeliegenden Dateien geändert haben. `requirements.txt` ändert sich selten, der App-Code dagegen oft. Wenn zuerst `requirements.txt` kopiert und `pip install` ausgeführt wird, kann Docker den (teuren) Install-Schritt aus dem Cache nehmen, solange sich die Dependencies nicht geändert haben. Das macht Builds bei Code-Änderungen deutlich schneller.

---

Was bewirkt `.dockerignore`? Welche Dateien sollten darin stehen?

Antwort:
`.dockerignore` schliesst Dateien und Ordner aus dem Build-Kontext aus, der an den Docker-Daemon geschickt wird. Das macht Builds schneller, kleiner und sicherer (keine Geheimnisse im Image). Typischer Inhalt: `.env`, `.git/`, `__pycache__/`, `*.pyc`, `.venv/`, `node_modules/`, `Dockerfile`, `*.md`, `.idea/`, `.vscode/`. Vor allem `.env` und `.git/` dürfen nie ins Image, weil sonst Passwörter und History mit ausgeliefert würden.

---

## 4. Systemtest

Funktioniert `/db-check` nach Ihrer Konfigurationsanpassung?

Antwort:
Ja. Aufruf von `http://localhost:8000/db-check` liefert `{"db":"connected"}`. Das bestätigt, dass `app/main.py` die `DATABASE_URL` korrekt aus der Umgebungsvariable liest und SQLAlchemy eine Verbindung zum Postgres-Container aufbauen kann.

---

Was zeigt der Endpunkt `/db-check` an, wenn die Verbindung funktioniert?

Antwort:
`{"db": "connected"}`. Im Fehlerfall liefert er stattdessen `{"db": "error", "detail": "<Fehlermeldung>"}`, wobei `detail` z.B. einen Verbindungsfehler oder ein falsches Passwort enthält.

---

## 5. Reflexion

Was war der wichtigste Schritt in dieser Woche?

Antwort:
Ehm als refresh nochmals alles zu machen

---

Was ist noch unklar oder möchten Sie besser verstehen?

Antwort:
Methoden um in Kubernetes mit envs umzugehen
