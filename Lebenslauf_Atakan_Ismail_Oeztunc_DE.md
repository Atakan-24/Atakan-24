# Atakan Ismail Öztunç

**Software Engineer | KI-Produkte & Automatisierung**

Remote | Offen für internationale Zusammenarbeit

**E-Mail:** atakanfisc@gmail.com  |  **GitHub:** https://github.com/Atakan-24  |  **Portfolio:** https://atakan-24.github.io/

## Profil

Software Engineer mit rund drei Jahren praktischer Produktentwicklung. Ich entwerfe, baue und betreibe komplette Systeme: einen nativen macOS-Recorder, den KI-Assistenten steuern können, ein Vertriebs-CRM mit Telefonie im Browser, Sprachassistenten, die Anfragen aufnehmen und Termine vergeben, eine Patienten-App mit Klinikportal, einen Discord-Bot für die Betreuung und Webseiten für lokale Betriebe. Ich arbeite über die ganze Kette von der Idee und Architektur bis zu Tests, Veröffentlichung und Betrieb und dokumentiere, was ich baue und was es bewusst nicht tut.

## Ausgewählte Produkte

### Simple REC | Native macOS-App, Swift / AppKit | Öffentliche Beta | simplerec.teamgoldllc.de

- Meeting- und Bildschirmrecorder für den Mac, dessen Ergebnis KI-Assistenten lesen und schneiden können: Bildschirm, Systemton und Mikrofon werden zu einem Verlauf aus Apps, Bildschirmtext und Gesprochenem.
- Eingebauter Editor mit Transkript, Fokus-Zoom und Stilbibliothek; Transkription und Texterkennung laufen lokal, nichts verlässt den Mac.
- MCP-Server, über den Claude Code, Codex oder Cursor mit Aufnahmen arbeiten ("schneide die Pausen aus meinem letzten Video").
- Produktseite live auf Deutsch und Englisch, kostenlose Beta (0.9.8) mit 30 Tagen Testzeit und Updates in der App.

### Team Gold CRM | Next.js, TypeScript, Supabase, Telnyx WebRTC

- Vertriebs-CRM für Kaltakquise mit Lead-Sammlung und -Bewertung, Telefonie im Browser und E-Mail-Nachfassen.
- Gesprächsauswertung mit menschlicher Freigabe und Automatisierung der Ansprache. Eine bereinigte öffentliche Fallstudie mit synthetischen Daten liegt auf GitHub.

### Sprachassistent "Alex" | Telnyx, Sprachausgabe, React

- KI-Empfang für Telefon und Web, der Anfragen aufnimmt, Angaben bestätigt und Termine vorschlägt, auf Deutsch und Englisch.
- Eingebaut in die Kundendemos unten; öffentliche Demo mit geführtem Anruf und Video-Pipeline auf GitHub.

## Kundenprojekte

Vorher/Nachher-Vergleiche stehen auf der Portfolio-Seite.

- **Entrümpelungsfirma, Deutschland:** WordPress-Seite als schnelle statische Seite neu gebaut, aus den Originalfotos und -texten. Build- und Prüfskripte in Python, selbst gehostete Schriften, keine externen Anfragen.
- **Mobiler Labordienst, USA:** Buchungswebsite, installierbare Patienten-App und ein Klinikportal mit zehn Bereichen (React, TypeScript, Supabase mit Row-Level-Security). Besuch live verfolgen, Paketstand, Sprachassistent, Englisch und Spanisch, Datenschutzseiten mit Blick auf US-Gesundheitsdaten.
- **Remote Rizq, Online-Coaching-Programm:** Discord-Bot in Python (discord.py, SQLite) für die tägliche Betreuung: gebündelte Morgenliste, Hinweise auf stille Teilnehmer in über 150 Kanälen, Terminerinnerungen sowie Anwesenheits- und Formularimporte. Jede Automatik aus, bis das Team sie einschaltet; 244 automatische Tests; läuft als Dienst auf einem Linux-Mini-PC.
- **Pflegedienst, USA:** Konzeptseite als eine React-App, in der ein Anruf über mehrere Seiten weiterläuft, mit virtueller Rezeption und übernommenen 225 Artikeln und 48 Gebietsseiten.

## Technische Schwerpunkte

- **Sprachen:** Swift, TypeScript, JavaScript / Node.js, Python
- **Web & Produkt:** React, Vite, Next.js, Full-Stack-Anwendungen, zweisprachige Seiten, Grundlagen zu Barrierefreiheit und Performance
- **Backend & Daten:** PostgreSQL, Supabase, SQLite, REST-APIs, Telnyx für Sprache und Nachrichten, Resend für E-Mail, Discord-Bots (discord.py)
- **Infrastruktur:** Linux-Server (Arch, Ubuntu), Tailscale, systemd- und launchd-Dienste, Vercel, Git-Sicherung über sechs Rechner
- **KI & Automatisierung:** LLM-Anwendungen, Sprachagenten, MCP-Server, Agent-Workflows, Auswertung und Leitplanken
- **Qualität & Zuverlässigkeit:** Tests, CI/CD, Regressionsschutz, Secret-Scanning, Fail-closed-Design
- **Medien:** Videoproduktion aus HTML, Sprachsynthese, lokale Transkription

## Berufliche Erfahrung

### Software Engineer & Builder | Team Gold LLC | 2023 - heute

- Entwicklung und Betrieb der Software hinter dem eigenen Geschäft von Team Gold und seinen Kundenprojekten: CRM, Sprachassistenten, Webseiten und Automatisierung.
- Produkte von Anfang bis Ende: native App, Web-Apps, Backend-Dienste, Veröffentlichung und Überwachung.
- Öffentliche Repositories mit Dokumentation, Tests, CI-Workflows, Architekturentscheidungen und benannten Grenzen.
- Ein kleines Team aus KI-Agenten auf eigenen Rechnern: Hermes plant und meldet sich in Discord, Codex erledigt Browser- und Rechercheläufe auf einem Mini-PC, Claude Code baut und prüft. Gemeinsames Gedächtnis und Git-Sicherung über macOS, Linux und Windows.

### Online Business | E-Commerce, Affiliate-Marketing, Content | früher und fortlaufend

- Online-Geschäfte in E-Commerce, Affiliate-Marketing und mit einem YouTube-Kanal.
- Ein kaufmännischer Blick auf Angebote, Kundenverhalten, Kundengewinnung und Experimente, der prägt, wie ich Produkte entwerfe.

## Arbeitsweise

- Ich bevorzuge kleine, klare Systeme, die sich leicht prüfen lassen.
- "Es funktioniert" ist für mich eine Annahme, bis Tests und Fehlerbehandlung sie stützen.
- Ich setze KI-Coding-Agenten bewusst ein, mit Vorgaben und Prüfung statt blindem Übernehmen. Jedes Projekt hat eine Übergabedatei, damit immer nur ein Agent daran arbeitet; Geld, Zugänge und Löschen bleiben bei mir.
- Ich halte fest, warum ein Entwurf so ist, welche Abwägungen es gab und was kaputtging.

## Öffentliche Engineering-Arbeit

- **git-secret-scan** (Python): Pre-Commit-Hook und GitHub Action gegen geleakte Schlüssel, 98 Tests, gemessener Benchmark.
- **multi-machine-agent-sync:** gemeinsamer Kontext und Git-Sicherung für Claude Code und Codex auf macOS, Linux und Windows.
- **Hermes Ricing** und **Arch Ricing Prayer Times** (Python, GTK): Quran-Lern-Plugins für eine Agenten-Desktop-App und Gebetszeiten als Linux-Hintergrund, beide veröffentlicht.
- **gh-radar** (Python): nur lesender GitHub-Überblick. Weitere kleine Werkzeuge auf GitHub: github.com/Atakan-24.

## Ausbildung

**Fachabitur | Fachrichtung Metalltechnik** | abgeschlossen

## Offen für

AI Engineer | Product Engineer | Full-Stack Engineer | Freiberuflicher Software Engineer | Technischer Berater

## Links

GitHub: https://github.com/Atakan-24 | Portfolio: https://atakan-24.github.io/ | E-Mail: atakanfisc@gmail.com
