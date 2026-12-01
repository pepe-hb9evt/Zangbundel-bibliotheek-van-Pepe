# Zangbundel bibliotheek van Pepe

( **English version** of this document available: [README.md](README.md) )

<br>

Eine Liederbibliothek für die App [Zangbundel](https://github.com/pe1mew/Zangbundel). Die App zeigt die Liedtexte gleichzeitig auf den Handys aller Sängerinnen und Sänger an; ein Leiter-Handy schickt die Lieder per Bluetooth. Die Lieder selbst kommen aus Bibliotheken wie dieser.

Diese Bibliothek enthält **gemeinfreie deutschsprachige Lieder**. Sie folgt dem Zangbundel-Bibliotheksformat 1.1 - vgl. https://github.com/pe1mew/Zangbundel/blob/main/design/song-format.md

<br>

## Herkunft Scripts

Konzept und Aufbau dieser Bibliothek sowie die Werkzeuge `scripts/validate.py` und `scripts/release.py` stammen aus [pe1mew/Zangbundel-bibliotheek](https://github.com/pe1mew/Zangbundel-bibliotheek) von Remko PE1MEW ([github.com/pe1mew](https://github.com/pe1mew)). Darauf aufbauend habe ich die Idee der Menüs für den Release-Prozess entwickelt. Remko hat die Idee aufgenommen und mein Python-Menü in abgeänderter Form als `release-menu.py` in seinem Projekt veröffentlicht (eine Kopie davon liegt nun auch in diesem Repository). Dieses Zusammenspiel freut mich. 

<br>

## Schnellstart

**Bibliothek in der App hinzufügen:** In der App die URL des Release-Index angeben:

```
https://raw.githubusercontent.com/<konto>/<repository>/main/releases.json
```

Oder die `.zbl`-Datei von der Release-Webpage herunterladen und in der App mit «Aus Datei importieren» öffnen.

**Lied hinzufügen, prüfen und veröffentlichen:**

```cmd
python menu-with-tutorial-for-release-process.py
```

Dieses Menü führt Schritt für Schritt bis zum Release (unter Windows gibt es zusätzlich `menu-for-release-process.bat`). Nur prüfen geht auch direkt:

```
python scripts/validate.py --strict --info .
```

<br>

## Ordnerstruktur

| Ordner und Dateien                           | Erläuterung                                                                                           |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| -- README.md                                 | Kurzübersicht (englisch)                                                                              |
| -- README_deutsch_german.md                  | Kurzübersicht (diese Datei)                                                                           |
| -- DOCUMENTATION.md                          | vollständige Dokumentation (englisch)                                                                 |
| -- DOCUMENTATION_deutsch_german.md           | vollständige Dokumentation                                                                            |
| -- zangbundel.json                           | Metadaten der Bibliothek                                                                              |
| -- LICENSE                                   | Lizenz der Liedersammlung (CC0 1.0)                                                                   |
| -- releases.json                             | Release-Index                                                                                         |
| -- menu-with-tutorial-for-release-process.py | Menü für Prüfung, Git-Schritte und Release                                                            |
| -- menu-for-release-process.bat              | Menü für Prüfung, Git-Schritte und Release                                                            |
| -- release-menu.py                           | Menü für Prüfung, Git-Schritte und Release                                                            |
| -- **songs/**                                | Jedes Lied ist eine .cho-Datei. Unterordner sind frei wählbar, d. h. ohne Einfluss auf die Bibliothek |
| -- **scripts/**                              | Werkzeuge zum Prüfen und Veröffentlichen                                                              |
| -- **.github/workflows/**                    | Skripts, die auf GitHub ausgeführt werden zur Kontrolle des Formats und des Release                   |

Alle Dateien im Detail auf: <br>[DOCUMENTATION_deutsch_german.md → Aufbau des Repositorys](DOCUMENTATION_deutsch_german.md#2-aufbau-des-repositorys).

<br>

## Vollständige Dokumentation

Alle Details – Aufbau, Liedformat, Urheberrecht, Releases und Veröffentlichung – stehen in [DOCUMENTATION_deutsch_german.md](DOCUMENTATION_deutsch_german.md).

<br>

## Vibe-Coding-Deklaration

Die von mir erstellte Software (vgl. Kapitel [Herkunft Scripts](#herkunft-scripts)) wurde mittels **Vibe Coding** erstellt: Die beiden Menüs (`menu-with-tutorial-for-release-process.py`, `menu-for-release-process.bat`) wurden von der KI Claude (Anthropic) geschrieben. Die Werkzeuge unter `scripts/` und das Menü `release-menu.py` stammen von Remko PE1MEW. Als Autor habe ich die Anforderungen und die beabsichtigte Funktionalität spezifiziert und in mehreren Etappen ergänzt; die KI hat den Code jeweils entsprechend geschrieben und angepasst. Auch die Projektdokumentation (README usw.) wurde KI-unterstützt verfasst. Die Liedtexte wurden KI-gestützt erfasst und sind gegen eine gemeinfreie Quelle zu prüfen.

Das Ergebnis habe ich bezüglich Funktionalität eingehend geprüft. Die Tests beschränkten sich auf das von aussen beobachtbare Verhalten (**Black-Box-Tests**).

Den Python-Code selbst habe ich weder gelesen noch bezüglich Qualität oder Sicherheit geprüft. Geprüft wurde lediglich, ob der Code gut und in englischer Sprache kommentiert ist, da dies eine der Vorgaben war.

Die Nutzung erfolgt auf eigenes Risiko (siehe auch die [Lizenz](LICENSE)). Wer den Code prüft und dabei Fehler oder Schwachstellen findet, ist herzlich eingeladen, ein [Issue auf GitHub](https://github.com/pepe-hb9evt/Zangbundel-bibliotheek-van-Pepe/issues) zu eröffnen.

<br>

## Lizenz

Die Lieder sind gemeinfrei (Public Domain). Die Sammlung (Auswahl, Abschriften, Metadaten, Dokumentation) und meine beiden Menüs im Hauptordner (`menu-with-tutorial-for-release-process.py`, `menu-for-release-process.bat`) stehen unter [CC0 1.0](LICENSE).

Die Werkzeuge unter `scripts/` und das Menü `release-menu.py` (vgl. Kapitel [Herkunft Scripts](#herkunft-scripts)) stammen aus [pe1mew/Zangbundel-bibliotheek](https://github.com/pe1mew/Zangbundel-bibliotheek) von Remko PE1MEW und stehen unter Apache 2.0 mit Commons Clause (siehe [scripts/LICENSE](scripts/LICENSE)).

<br>

## Autor

Pepe HB9EVT, https://github.com/pepe-hb9evt <br>mit Unterstützung durch die KI Claude von Anthropic (vgl. Kapitel [Vibe-Coding-Deklaration](#vibe-coding-deklaration))

<br>

## Ist dir dieses Tool einen Kaffee wert?

Wenn dir diese Software gefällt und du sie wiederkehrend verwendest, würde sich der Autor über einen Batzen in seine Kaffeekasse sowie eine kurze Nachricht freuen:<br>
https://buymeacoffee.com/pepe.hb9evt
