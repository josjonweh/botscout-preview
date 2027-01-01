# BotScout – Vorschau

Robotervergleich als Webanwendung (`index.html` mit Bildern in `bilder/`), als einzelne Offline-Datei `botscout-offline.html` und mit eigenen Seiten je Modell, Bauart und Vergleich (`roboter/`, `vergleich/`, `en/`). Offline-Datei und Seiten erzeugt `tools/build-pages.cjs` im Repo BotScout, nicht von Hand ändern. Link: https://josjonweh.github.io/botscout-preview/

- **Stufe:** 1 (Preview), keine finale Version. `noindex`, kein Tracking, kein Passwort.
- **Version:** 001.27 vom 01.01.2027, aufgebaut auf Version 001.
- **Starten:** `botscout-offline.html` im Browser öffnen. Eigene Einträge bleiben nur im jeweiligen Browser, Sicherung über „Daten“ als JSON.
- **Links:** Filter, Vergleiche und Modelle stehen in der Adresszeile und lassen sich teilen, zum Beispiel `#vergleich=spot,b2` oder `#kategorie=Cobot&kg=10`. Finder unter `#finder`, Kostenrechner unter `#rechner`.
- **Magazin:** Artikel direkt erreichbar über `#artikel-akku` (Akku und Schicht), `#artikel-preis` (Preise humanoider Roboter) und `#artikel` (Rollen oder Beine). Übersicht aller Artikel unter `magazin/` und `en/magazine/`.
- **Grenzen:** Zahlenwerte vom 23. bis 29.12.2026 mit Herstellerseiten abgeglichen, bestätigte Werte tragen Quellenlink und Abrufdatum. Nicht unabhängig geprüft. GR-2 und ANYmal waren nicht abrufbar. „Belegt“ auf den Karten zählt Kernwerte mit Herstellerquelle. Atlas, Spot, Stretch, UR5e und das Artikelbild sind eigene Renderings, teils mit offenen 3D-Modellen aus der MuJoCo Menagerie (BSD, Apache 2.0). Bei allen anderen Bildern sind die Rechte ungeklärt, sie sind vor einer finalen Veröffentlichung freizugeben oder zu ersetzen; Quellen stehen unter „Bildquellen“.
- **Zurück zum vorherigen Stand:** `git revert` des letzten Commits (vorher: `f641358`).
