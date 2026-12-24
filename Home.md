# Spieltisch – Wiki

![Spieltisch aus Sicht der Spielleitung: Karte mit Figuren, rechts Protokoll und Würfel](https://raw.githubusercontent.com/wiki/Rn11/VTT-demo/bilder/tisch-sl.webp)

Kostenloser, selbst betreibbarer virtueller Spieltisch für Pen-&-Paper-Runden (D&D 5e, Call of Cthulhu,
Delta Green, Shadowdark, Mörk Borg oder frei). Spieler brauchen kein Konto, nur einen Einladungslink.

## Spielen

| Seite                                          | Inhalt                                                                     |
| ---------------------------------------------- | -------------------------------------------------------------------------- |
| [Spielleitung](Spielleitung)                | Abenteuer, Szenen, Figuren, Nebel, Licht, Wände, Reisen, Handouts, Spieler |
| [Spieler](Spieler)                          | Beitreten, Karte bedienen, eigener Charakter                               |
| [Charakterbögen](Charakterboegen)           | Geführte Erstellung, Regeln je System, eigene Vorlagen                     |
| [Würfeln](Wuerfeln)                         | Syntax, Vorteil/Nachteil, Schnellwürfe, 3D-Würfel                          |
| [Kampf](Kampf)                              | Initiative-Leiste, Effekte, Runden, Begegnungen                            |
| [Zufallstabellen](Zufallstabellen)          | Tabellen anlegen und würfeln                                               |
| [Kompendium](Kompendium)                    | Monster, Gegenstände, Zauber für fünf Systeme, eigene Einträge             |
| [Musik und Geräusche](Musik-und-Geraeusche) | Playlists, Ambiente, Lautstärke                                            |
| [Bibliothek](Bibliothek)                    | Bilder und Töne über Abenteuer hinweg                                      |
| [Tablet und Sprache](Tablet-und-Sprache)    | Touch-Bedienung, Handy-App, Lesbarkeit, Deutsch/Englisch                   |
| [Export und Import](Export-und-Import)      | Abenteuer als ZIP sichern und teilen                                       |

## Betreiben

| Seite                                               | Inhalt                                                                |
| --------------------------------------------------- | --------------------------------------------------------------------- |
| [Installation](Installation)                     | Lokal, Windows, Docker                                                |
| [Hosting](Hosting)                               | Server, Caddy, nginx, Cloudflare                                      |
| [Sicherheit und Backups](Sicherheit-und-Backups) | Absicherung, tägliche Sicherung, Wiederherstellen, Umgebungsvariablen |
| [Fehlersuche](Fehlersuche)                       | Häufige Probleme                                                      |

## Entwickeln

| Seite                           | Inhalt                                     |
| ------------------------------- | ------------------------------------------ |
| [Architektur](Architektur)   | Aufbau, Datenfluss, Persistenz             |
| [Protokoll](Protokoll)       | WebSocket-Nachrichten                      |
| [Sichtbarkeit](Sichtbarkeit) | Geheimnisse der Spielleitung, Filterregeln |
| [Entwicklung](Entwicklung)   | Befehle, Tests, CI, Konventionen           |

Aktuelle Version: **1.3.0**, siehe [Änderungsliste](https://github.com/Rn11/VTT-demo/blob/main/CHANGELOG.md).

Lizenz: MIT (`LICENSE`), Kompendium-Inhalte aus dem SRD 5.1 und Regeln aus dem SRD 5.2.1 unter CC BY 4.0, Drittpakete in `NOTICE`.

Gliederung der Wiki-Seiten: Markdown unter `docs/wiki/`. Stand: siehe `git log`; neue Funktionen
werden hier ergänzt, sobald sie auf `main` sind.
