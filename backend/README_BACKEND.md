# PulseCRM Backend (PHP)

Dieses Backend stellt eine einfache REST-API für dein vorhandenes Frontend bereit.

## Verzeichnisstruktur
```
backend/
  config.sample.php        -> Vorlage für Konfiguration (DB / optional Gemini Key)
  config.php               -> DEINE echte Datei (nicht ins Git!)
  db.php                   -> DB Verbindung & Helper
  helpers.php              -> Utility / JSON Response
  middleware.php           -> Auth / Rollen
  bootstrap.php            -> Gemeinsames Include + Session + Header
  schema.sql               -> MySQL Schema (einmal ausführen)
  public/
    index.php              -> Front Controller / Router
    .htaccess              -> Rewrite für schöne Pfade /api/...
  routes/
    auth.php
    users.php
    teams.php
    contacts.php
    opportunities.php
    todos.php
    ai.php                 -> Optionaler KI Score (Gemini)
```

## Einrichtung
1. Ordner `backend/` per SFTP hochladen unter `crm.bausch-ohg.de/backend/` oder direkt ins Root falls du `/api` als Unterpfad nutzt (siehe Punkt 5).
2. `config.sample.php` kopieren zu `config.php` und Werte eintragen.
3. `schema.sql` in MySQL (phpMyAdmin) ausführen (legt Tabellen + Demo-Admin an: admin@pulsecrm.de / password123).
4. Prüfe: Aufruf `https://crm.bausch-ohg.de/api/auth/me` sollte `{ "user": null }` liefern (wenn nicht eingeloggt).
5. Frontend (dist) muss die API unter `/api` erreichen; falls du es in Unterordner legst, API_BASE in `api.ts` anpassen.

## Optional: KI Score
`gemini_api_key` in `config.php` setzen. Endpoint: POST /api/ai/score/{id}

## Sicherheit / Hinweise
- Sessions (PHP) für Auth. Cookies SameSite=Lax (Standard).
- Passwort Hash mit BCRYPT.
- CORS nicht notwendig (gleiche Domain). Bei Subdomain-Konstellationen ggf. Header ergänzen.
- `backend/config.php` NICHT committen (Ignore Eintrag vorhanden).

Viel Erfolg!