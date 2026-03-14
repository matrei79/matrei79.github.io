# Matthias Reichart — Homepage

Diese statische Startseite wird per GitHub Pages bereitgestellt.

Kurzanleitung (User-Site: `matrei79.github.io`)

1) Prüfe, dass du im Projektverzeichnis bist:

```bash
cd /Users/matthias/RiderProjects/homepage
```

2) Optional: .gitignore erstellen (falls noch nicht vorhanden):

```bash
printf "%s\n" ".DS_Store" "node_modules/" ".env" > .gitignore
```

3) Lokales Git initialisieren und Commit (falls noch nicht geschehen):

```bash
git init -b main
git add .
git commit -m "Initial commit: static site"
```

4) Remote-Repository auf GitHub erstellen und pushen (mit gh CLI):

```bash
gh auth login
gh repo create matrei79.github.io --public --source=. --remote=origin --push
```

Alternativ: Manuell auf https://github.com/new ein Repo namens `matrei79.github.io` erstellen und dann:

```bash
git remote add origin git@github.com:matrei79/matrei79.github.io.git
git branch -M main
git push -u origin main
```

5) Custom Domain: `CNAME` wurde bereits hier ins Repo gelegt (enthält: `www.matthias-reichart.de`).

DNS‑Konfiguration beim Domain-Provider:
- Für `www` (empfohlen): lege einen CNAME-Eintrag an:
  - Host/Name: `www`
  - Typ: `CNAME`
  - Wert/Target: `matrei79.github.io`

- Optional: Für die Root-Domain (`matthias-reichart.de`) A-Records zu GitHub Pages IPs hinzufügen:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153

6) Auf GitHub: Repository → Settings → Pages prüfen. Warte auf SSL-Provisioning und aktiviere `Enforce HTTPS`.

Wichtig:
- Das Repo muss `matrei79.github.io` heißen, damit GitHub automatisch die User-Site an der Root-URL bereitstellt.
- Gib keine Geheimnisse in das Repo; verwende GitHub Secrets für Actions falls nötig.

Wenn du möchtest, kann ich zusätzlich eine GitHub Actions Workflow-Datei für automatisches Deploy anlegen oder die `CNAME`/`README`/`.gitignore` direkt committen (lokal) — sag mir kurz, ob ich die Dateien hier auch gleich für dich committen soll.
