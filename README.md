# Korb kassieren

Eine schlanke Einkaufslisten-App für Browser und Handy, komplett in einer HTML-Datei, ohne Server, ohne Anmeldung und ohne Build-Schritt.

## Funktionen

- **Liste:** Artikel abhaken (Kästchen oder Name antippen). Abgehakte bleiben an ihrer Position. „Haken zurücksetzen“, „Abgehakte entfernen“ und „Liste löschen“ unter der Liste. Liste kopieren über das Icon oben rechts.
- **Hinzufügen:** Freitext-Eingabe, mehrere Artikel mit Komma (`Milch, Mehl, Äpfel`). Mengenangaben werden nicht angezeigt. Feste Artikel nach Kategorien zum Antippen. Über „Artikel bearbeiten“ neue Artikel mit Kategorie (Dropdown) anlegen oder durch Antippen entfernen.
- **Rezepte:** über die untere Leiste. Zutaten antippen setzt sie direkt auf die Liste. Rezepte anlegen, bearbeiten (Zutaten per Griff sortieren) und löschen. Das Icon wird am Rezeptnamen erkannt (z. B. Nudeln, Suppe, Frühstück).
- **Rückgängig** beim Löschen eines Rezepts.
- **Offline & installierbar** (PWA): Auf dem Handy über „Zum Startbildschirm hinzufügen“ wie eine App nutzbar.

Alle Daten werden **lokal im Browser** gespeichert (`localStorage`). Sie werden nicht zwischen Geräten synchronisiert.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (HTML, CSS, JavaScript) |
| `manifest.json` | App-Name, Farben und Icons für die Installation |
| `sw.js` | Service Worker für die Offline-Nutzung |
| `icons/` | App-Icons |

## Auf GitHub hochladen

1. Auf [github.com](https://github.com) ein neues Repository anlegen, z. B. `einkaufsliste` (öffentlich).
2. **„uploading an existing file“** wählen und alle Dateien samt Ordner `icons` hineinziehen, dann **Commit changes**.

Oder per Kommandozeile im entpackten Ordner:

```bash
git init
git add .
git commit -m "Einkaufsliste"
git branch -M main
git remote add origin https://github.com/DEIN-NAME/einkaufsliste.git
git push -u origin main
```

## Als Webseite veröffentlichen (GitHub Pages)

1. Im Repository: **Settings → Pages**
2. Unter „Build and deployment“: Source **Deploy from a branch**, Branch **main**, Ordner **/ (root)**, dann **Save**.
3. Nach ein bis zwei Minuten ist die App erreichbar unter:
   `https://DEIN-NAME.github.io/einkaufsliste/`

### Auf dem Handy installieren

- **iPhone (Safari):** Teilen-Symbol → „Zum Home-Bildschirm“
- **Android (Chrome):** Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“

## Lokal testen

Die Datei `index.html` lässt sich direkt im Browser öffnen. Für die Offline-Funktion braucht es einen kleinen lokalen Server, z. B.:

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen.

## Updates

Nach Änderungen an `index.html` in `sw.js` die Versionsnummer erhöhen (`einkaufsliste-v1` → `einkaufsliste-v2`), damit installierte Apps die neue Version sicher laden.
