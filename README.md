# Französisch-Sprint

Eine kleine Übungs-App für Französisch (ca. 8.–10. Klasse). Sie läuft komplett im Browser, braucht keinen Server und funktioniert nach dem ersten Laden auch **offline**.

Geübt werden Présent, Imparfait, Futur simple und Conditionnel présent, Si-Sätze (Typ 1 und 2) sowie Übersetzungen Französisch → Deutsch. Alle Aufgaben werden lokal aus einer eingebauten Konjugations-Engine erzeugt. Die Schwierigkeit passt sich automatisch an (3 schnelle richtige Antworten: eine Stufe hoch, 2 Fehler oder zu langsam: eine Stufe runter).

Fortschritt und eigene Einträge werden nur lokal auf dem Gerät gespeichert (`localStorage`). Es werden keine Daten an Dritte gesendet.

## App öffnen

`https://clavainnevil.github.io/franzoesisch/`

## Auf dem iPhone installieren

1. Den Link in **Safari** öffnen (einmal mit Internet).
2. **Teilen** → **Zum Home-Bildschirm**.
3. Die App vom Home-Bildschirm starten. Zum Test: einmal öffnen, Flugmodus an, App neu starten.

## Eigene Vokabeln und Sätze

Im Tab **➕ Eigene** lassen sich Einträge (Französisch → Deutsch) per Formular oder als JSON ergänzen:

```json
[
  { "fr": "le chien", "de": "der Hund" },
  { "fr": "J'ai faim.", "de": "Ich habe Hunger.|Ich bin hungrig." }
]
```

Mehrere richtige deutsche Lösungen werden mit `|` getrennt. Zusätzlich sind Varianten in geschweiften Klammern möglich, z. B. `Wir {schicken/senden} ein Paket.`

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die App selbst |
| `manifest.json` | Name, Icon und Darstellung als App |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `icons/` | App-Symbole |

## Veröffentlichen (GitHub Pages)

1. Alle Dateien ins Repository hochladen (Ordner `icons` mitnehmen).
2. **Settings → Pages**: Branch `main`, Ordner `/ (root)`, speichern.

## Änderungen einspielen

1. `index.html` ersetzen.
2. In `sw.js` die Zeile `const CACHE = PREFIX + 'v2';` hochzählen (`v2`, `v3`, …).
3. Auf dem Gerät die App einmal mit Internet öffnen und neu starten.

## Sicherheit

Statische Dateien ohne Server, Datenbank oder Login. Es werden keine externen Skripte, Schriften oder Bilder geladen. 
