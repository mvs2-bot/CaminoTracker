# CLAUDE.md – CaminoTracker

Private PWA-Übersicht der gelaufenen Jakobswege (Kennzahlen, Karte mit GPX-Tracks, Etappen, Unterkünfte) unter `/CaminoTracker/` auf GitHub Pages.
Kein Build, kein npm: reines HTML/CSS/JS, Alpine.js `3.14.1`, supabase-js und Leaflet `1.9.4` per CDN.
Sprache in UI, Kommentaren und Commits: Deutsch. Ausführliche Beschreibung: `README.md`.

## Arbeitsweise
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push. Hängt Code von einer noch nicht eingespielten Migration ab: erst nach Stefans „eingespielt“ pushen.
- Nicht das ganze Repo einlesen: per `grep -n` gezielt die betroffene Stelle öffnen.
- Vor dem Push selbst prüfen: JS-Syntax (`node --check`, Inline-Skripte), IDs/Referenzen, Hell + Dunkel, alle drei Anzeigearten.
- Bei Änderung an Architektur oder Dateistruktur diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Nur URL + öffentlicher Publishable Key im Code; niemals `service_role`/secret Key.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | komplette App: CSS (`<style>`), Markup, Alpine-Komponente, Daten und Karte |
| `globe.js` | `CaminoGlobe`: Ansichten **Globus** und **Equal Earth** über der Leaflet-Karte (angepasste Kopie von `travelbase/shared/globe.js`; d3-geo + world-atlas per jsDelivr mit SRI, erst beim ersten Wechsel) |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `supabase/` | alte SQL-Datei (maßgeblich sind die Migrationen in `supabase-core`) |
| `manifest.json`, `icon.svg`, `apple-touch-icon.png`, `icons/` | PWA (kein Service Worker) |
| `README.md`, `PRODUCT.md` | Funktionsbeschreibung, Entscheidungen |

## Hinweise
- Tabellen `camino_routes`, `camino_stages`, `camino_stays`; RPCs `camino_is_owner`, `camino_can_view`, `overall_app_role`. Daten privat (nur Eigentümer bzw. freigegebene Betrachter, per RLS).
- Handy (< 768 px): schwebende Tab-Leiste, Übersicht und Karte als getrennte Seiten (`.ov.m-map`). Jahres-Filter teilen sich dort die Breite (Raster, bricht um, nie seitlich scrollen), „Unterkünfte“ ist ein Knopf in der Karte (`.map-pins`), ab 768 px ein Chip.
- Die Seite dient zum Zeigen: Anlegen (Camino, Unterkunft) gibt es nur im Profil bzw. Kontomenü unter „Neu anlegen“ (`openNew()`), keine weiteren Anlegen-Knöpfe. Bearbeiten per Stift bzw. Antippen der Unterkunft.

## Karte (`index.html` Abschnitt „Karte“, `globe.js`)
- Größe und Nachholen des Zeichnens regelt allein `watchMap()` (ResizeObserver, Leaflet mit `trackResize: false`); keine `setTimeout(invalidateSize)`. `M.dirty` = Karte war beim Zeichnen unsichtbar, `M.moved` = Ausschnitt selbst verschoben, dann nicht neu einpassen.
- `load()` blendet die Seite nur beim ersten Laden aus (`firstLoad()`), sonst misst Leaflet 0 px.
- Jahres-Filter (`focus`): alle drei Ansichten zeigen nur, was `shownRoutes()`/`shownStays()` liefern (gewählter Weg mit seinen Unterkünften); andere Wege sind ausgeblendet, nicht abgeblendet.
- Kacheln nur über `tileLayer()` (Wiederholung, `retryTiles()` bei Netz/App zurück), Kartenstile in `STYLES`. Fehlt Leaflet, lädt `loadLeaflet()` von unpkg nach.
- Gemerkt je Gerät: `camino-map-view` (Karte/Globus/Equal Earth), `camino-map-style`. Unterkünfte (`showPins`) sind bei jedem Laden aus, bewusst nicht gemerkt. Farben des Globus: `--gl-…`.

## Supabase
- Gemeinsames Core-Projekt, supabase-js `2.45.4` per CDN. **Schema liegt ausschließlich im Repo `supabase-core`** (Präfix `camino_`): Schemaänderung = dort neue Migration + Test, eigener Commit dort.

## Design
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, Karten auf Grau, Linien-Symbole statt Emojis, Theme in `localStorage['overall-theme']`.
- Akzent Camino-Blau `--p1` (`#1f4e9c`, dunkel `#8fb4f5`) wie im Icon; Muschelgelb `--lichen` nur als Zweitfarbe (Unterkünfte, Sterne, Kartenpunkte).
- Neue Farben nur als CSS-Variable (hell **und** dunkel), nicht hart im Markup. `prefers-reduced-motion` beachten.

## Anzeigearten (Handy · Tablet · Desktop)
- Umsetzung hier: Inhalt bis 1080 px, ab 1600 px 1320 px und Schrift 15 px, Karte höher; Touch-Block `(pointer: coarse)` am Ende des `<style>`.
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
