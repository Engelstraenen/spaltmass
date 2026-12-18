# PROJEKT-MASTERFILE – KFZ-SACHVERSTÄNDIGER KORKMAZ (ehemals Demo SPALTMASS)
Gilt zusätzlich zur globalen Masterfile (~/.claude/CLAUDE.md).

## 1. Ziel und Endprodukt
Muster-/Demo-Webseite für Kfz-Sachverständige (Kfz-Gutachter), Akquise-Demo wie WARMHERZ, FARBKANTE, LICHTBOGEN. Fiktive Firma „SPALTMASS – Kfz-Sachverständige“. Modern, cool, praxisnah, löst echte Probleme der Gutachter-Firmen.

Probleme, die die Seite lösen soll:
- Geschädigte wissen nicht, dass sie den Gutachter bei unverschuldetem Unfall frei wählen dürfen und die gegnerische Versicherung zahlt (Versicherer steuern zu eigenen Gutachtern).
- Schnelligkeit: Erreichbarkeit 24/7, Vor-Ort-Termin in 24 h, Gutachten in 48 h.
- Schaden digital melden (Fotos per Handy/Chat), weniger Telefon-Pingpong.
- Vertrauen/Kompetenz sichtbar machen (Messtechnik, Lackschichtdicke, Spaltmaß, versteckte Schäden).
- Nachwuchs/Fachkräfte (Kfz-Meister, Ingenieure → Sachverständige): eigenes Recruiting-Kapitel.

## 2. Qualitätsanspruch & Referenzen
Aufbau wie FLUTLICHT27/FARBKANTE: Film-Kapitel (Scroll spult Video) ↔ Motion Design, Vorher → Arbeit → Ergebnis, Bewertungen bewegt, mobil-optimiert.

## 3. Regeln für dieses Projekt
Gratis zuerst (sjinn Unlimited). Bezahlt nur nach OK. Keine Preise/Euro in Storyboards.

## 4. Skills, Plugins, Agenten, MCP
| Name | wofür |
|---|---|
| claude-in-chrome | sjinn.ai Storyboards/Bilder/Videos |

## 5. Zugänge
sjinn.ai im Chrome eingeloggt ✅ · GitHub (gh) prüfen vor Push

## 6. Workflow & Freigabepunkte
1. 3 Storyboards (SPSB-1/2/3) → Eugen wählt
2. Motivliste 4K + First Frames → Freigabe
3. Video-Drafts → Freigabe → Endrender MiniMax H3 2K (nach OK)
4. Seite bauen, Handy-Check 4 Größen, GitHub Pages

## 7. Befehle
- Vorschau: `python3 tools/serve.py 4393` → http://127.0.0.1:4393/
- Bilder: `python3 tools/assets.py` (assets-roh/4k → site/assets/img)
- Video: `python3 tools/video.py <roh.mp4> hero|messen|karriere` (All-Intra + Handy-Ausschnitt, schreibt vid.js)
- Veröffentlichen: `git push` + `git subtree split --prefix site -b gh-pages && git push -f origin gh-pages` → https://engelstraenen.github.io/spaltmass/
- Prüfen: `python3 tools/check.py <url> <ordner> 1440x900 schaden:0,...` · Handy: `python3 tools/mobil_check.py <url> <ordner>`

## 8. Offene Fragen
- PS-07 4K (sjinn) austauschen, wenn fertig

## 9. Entschieden
- 23.11.2026: Fiktiver Name SPALTMASS (Profi-Begriff Spaltmaß, Gewerk eindeutig). Storyboards: 1 „Streiflicht“ (schwarz/Cyan), 2 „Die Unfallnacht“ (Nacht/Orange, 24-h-Geschichte), 3 „Das Labor“ (hell/Signalgelb, Explosionszeichnung, Lackschichten). Prompts `konzepte/prompts.md`.
- 23.11.2026: Eugen wählt Storyboard 1 „Streiflicht“. Motive `konzepte/motive.json`, Seite `site/`.
- 23.11.2026: Restliche 4K-Motive gratis abwarten (bezahlt ca. 750 Credits abgelehnt).
- 24.11.2026: Video-Drafts auf Dreamina Seedance 2.5 720P Unlimited (kontoweit nur 1 gleichzeitig). FACHLICH (Eugen): Lackschichtdicken-Messer nur auf glatten, heilen Bauteilen (Vorschaden/Nachlackierung finden), NIE in der Delle. Delle = Foto + Maßstab + Spaltmaß. Messen-Szene zeigt den Gutachter an der HEILEN Seite (Delle nicht im Bild). Bild-Edits behalten die Handposition des Referenzbilds → für neue Handlung neu komponieren, nur Auto/Studio als Referenz. Startbilder vor dem Senden klein selbst auf fachliche Richtigkeit prüfen (02B/02C gingen falsch raus). Griff (Eugen): Messgerät fest in der ganzen Hand (Finger drum, Daumen seitlich, Sensor senkrecht mit Druck), nie locker mit Fingerspitzen; im Prompt ausdrücklich als GRIP-Absatz.

## 10. Ablage
Code: dieser Ordner. Storyboards: `konzepte/`. Rohmedien: `assets-roh/` (gitignore).
- 25.11.2026: Neuaufbau, Eugen wählt Storyboard 1 „Drehteller“ (SPSB-4, konzepte/4-drehteller.jpg): ein Unfallauto auf Drehteller, Scroll umkreist und zoomt in Dellen, jede Delle = Kapitel, eine durchgehende Geschichte. Farbwelt Aubergine #1d1420 + Mint #7ff2c8. Altes Schema (Streiflicht) abgelöst. Drehbuch konzepte/umbau-drehbuch.md, Motive konzepte/motive-drehteller.json (Schäden alle RECHTS: Tür hinten rechts = Delle 01).
- 25.11.2026 (Eugen): KEINE Lackfarben/Farb-Konfigurator – ein Kfz-Gutachter wählt keine Farben. Interaktionen nur aus der echten Gutachter-Arbeit: Schaden vermessen, Reparaturkosten / Wiederbeschaffungswert / Restwert, 130-%-Regel, Wertminderung, Nutzungsausfall, Vorher/Nachher, Bagatell-Check. Farb-Motive d10–d12 gestrichen.
- 25.11.2026: Basis Vorlage motionsites „Veyra Electric“ (szene.css/szene.js), Hotspots 01 Delle Tür · 02 Kotflügel · 03 Stoßfänger · 04 Fahrzeugwert · Vorher/Nachher.
- 25.11.2026 (Eugen, wütend): Veyra-Rahmen-Bühne war falsch (Vorlage 1:1 kopiert, Rahmen + danach Zoom ergibt keinen Sinn). Seite folgt jetzt dem Storyboard 1 (vollflächig, kein Rahmen), Vorlage nur Inspiration. Landing: Auto groß und mittig; Besucher tippt aufs Auto, wo es kaputt ist, kommentiert, schickt ab, DANACH anrufen (Gutachter hat die Meldung im Postfach). Google-Bewertungen sichtbar (Beispiel, Firma erfunden). Drehteller muss sich als echter Film drehen (Dreamina). Farbe Aubergine gefällt nicht → 3 neue Studiofarben (SPF-1 Lichtgrau/Signalrot, SPF-2 Schiefer/Koralle, SPF-3 Sand/Ziegelrot) zur Wahl.
- 25.11.2026 (Eugen: „mit Zollstock und Schieblehre, Lachnummer“): GUTACHTER-WERKZEUG FACHLICH RICHTIG (recherchiert): Digitales Lackschichtdicken-Messgerät (magnetinduktiv/Wirbelstrom, Fe + Alu, auf HEILEN Teilen), Spaltmaß mit Spaltmaßlehre/Messkeil (Edelstahl, mm-Skala) bzw. Fühlerlehrensatz, links/rechts vergleichen (Werk ca. 3,0–4,5 mm, >1 mm Unterschied auffällig), Delle sichtbar machen mit Streifenlicht (LED-Reflexionstafel/Dellenlampe), Fotodoku mit Systemkamera + Blitz nach Baugruppen, Tablet/Laptop mit Kalkulationssoftware (DAT SilverDAT / Audatex, FIN-Abfrage, Zustandsprotokoll), Fehlerspeicher auslesen (Diagnose). Strukturschaden: Karosserievermessung auf der Richtbank in der Werkstatt. NIE Zollstock, Schieblehre, Maßband in Bildern/Prompts.
- 25.11.2026: Eugen wählt Storyboard „Die Prüfstraße“ (SPSB-7B, konzepte/7b-pruefstrasse.png): Auto fährt beim Scrollen durch einen Streifenlicht-Prüftunnel. Farbwelt Schiefer #1e252b + Koralle #ff6b57. Landing: Auto mittig am Tunneleingang, Schaden antippen + Kommentar → abschicken → Gutachter anrufen. Panels: 1 Landing/Pins, 2 Gemeldet + Anrufen, 3 Streifenlicht zeigt Dellen, 4 Spaltmaßlehre + Lackschicht an heilen Teilen, 5 Werte + 130-%-Tacho, 6 Gutachten aus dem Druckerschlitz, 7 repariert ins Tageslicht, 8 Karriere am Leitstand, 9 Handy + Google-Karte. Drehteller/Aubergine abgelöst.
- 25.11.2026: Eugen bestätigt die Abnahme Prüfstraße („CONFIRMED“). Live https://engelstraenen.github.io/spaltmass/ (Commit 277555f, v=38), Abnahme https://claude.ai/artifact/2khcZ7Z91TPtx2PznztUBR. Alte Drehteller-Seite gelöscht. Pages = legacy gh-pages, braucht site/.nojekyll. Offen nur: PS-07 in 4K von sjinn tauschen, sobald es kommt.
- 18.12.2026: Seite wird echte Kundenseite für **Kfz-Sachverständiger Korkmaz** (Kemal Korkmaz, DGuSV, Postfach 58618 Iserlohn, Tel./WhatsApp 0155 60822754, info@kfz-sv-korkmaz.de, alte Seite www.kfz-sv-korkmaz.de). Name SPALTMASS komplett ersetzt, alle Demo-Hinweise raus. Neu: impressum.html, datenschutz.html, agb.html (Texte von seiner Seite, Impressum auf § 5 DDG, Datenschutz um GitHub-Hosting + WhatsApp ergänzt, keine Cookies), ueber-mich.html (ersetzt karriere.html, Bewerbung entfällt, Einzelunternehmer). Schadensmeldung schickt per WhatsApp (vorausgefüllter Text, Fotos bleiben auf dem Gerät). Keine erfundenen Google-Zahlen: Link „Bewertungen auf Google lesen“. Keine erfundenen Fristen (48 h Gutachten / 24 h vor Ort / 15-Min-Rückruf entfernt), nur was Korkmaz selbst verspricht: 24/7, NRW-weit vor Ort, Abwicklung mit Versicherung + Anwalt.
- 18.12.2026: Alle Bilder per KI (Real-ESRGAN general-x4v3, ONNX auf CPU, 72 % KI + 28 % Lanczos) auf 3840×2160 hochgerechnet, Scroll-Film v1 ebenfalls auf 4K. Offen beim Kunden: echte Straßenadresse fürs Impressum (Postfach reicht rechtlich nicht), PLZ 58618 vs. 58640 klären, „Umsatzsteuer-ID“ auf alter Seite ist eine Steuernummer, WhatsApp-Link der alten Seite (wa.me/15560822754) ist falsch.
