# Zusammenarbeit an der Heizungsdokumentation

Dieses Repository ist die gemeinsame technische Wissensbasis für eine Bosch-Heizungsanlage mit CW 400, zwei Heizkreisen und Hybridbetrieb. Es dient der Bestandsaufnahme, dem Vergleich von Einstellungen und dem nachvollziehbaren Austausch zwischen Menschen und KI-Agenten.

## Einstieg

- Zu Beginn den aktuellen Stand von `main` und die aktuelle `README.md` lesen. Abschnitte 1, 7 und 9 enthalten Abweichungen, offene Hybridfragen und das bisherige Prüfprotokoll.
- Bei einer bereits ausgecheckten Kopie vor der Bearbeitung `git fetch` bzw. `git pull` verwenden und eigene laufende Änderungen erhalten. Bei einem GitHub-Connector die aktuelle Dateiversion und deren SHA abrufen.
- Antworten und die Dokumentation auf Deutsch verfassen. Dateinamen und Commit-Messages auf Englisch.

## Fakten und Änderungen

- Früher dokumentierter Sollstand, tatsächlich abgelesene Einstellungen, momentane Messwerte, Empfehlungen und offene Fragen unterscheiden. Datum, Quelle bzw. Anzeigenbezeichnung und betroffenen Heizkreis angeben.
- Bei neuen überprüften Fotos oder Messwerten die betroffenen Tabellen in `README.md` gezielt ergänzen. Eine wirklich vorgenommene Änderung zusätzlich im Änderungs- und Prüfprotokoll mit altem Wert, neuem Wert, Datum und Grund eintragen. Vorschläge als solche kennzeichnen.
- Unbekannte Werte offen lassen. Vorlauf-Soll und Vorlauf-Ist, Reglerfreigabe und tatsächlichen Kompressorbetrieb auseinanderhalten. Bei Zählerständen den Ablesetag und den bekannten bzw. unbekannten Zeitraum festhalten.
- Aussagen zur Anlage nach Möglichkeit mit den Bosch-Handbüchern und bei Trinkwasserfragen mit geeigneten aktuellen fachlichen Quellen belegen. Bei unklarer Hardwarekonfiguration zuerst die betroffenen Anzeigen oder das Modell erfragen.
- Einstellungen an der physischen Anlage bleiben eine Entscheidung des Betreibers. Neue Vorschläge, insbesondere zur Trinkwasserhygiene, Schutzgrenzen oder Hybridstrategie, mit ihrem Grund und erforderlichen anlagenspezifischen Informationen begründen.

## Gemeinsames Arbeiten über GitHub

- Vor einem Schreibzugriff den aktuellen Stand erneut prüfen und Beiträge anderer Agenten erhalten. Gezielt die betroffenen Abschnitte bearbeiten und Widersprüche kenntlich machen.
- Sind Änderungen direkt autorisiert und Schreibrechte vorhanden, kann `README.md` im gemeinsamen Repository aktualisiert werden. Bei paralleler Arbeit oder umfangreichen Vorschlägen sind separate Branches und Pull Requests sinnvoll.
- Ohne Schreibrechte ist ein Fork mit Pull Request möglich. In Chat-Oberflächen ohne Schreibzugriff den vorgesehenen Markdown-Abschnitt bzw. Änderungsvorschlag zum Übernehmen liefern.
- Nach einer Veröffentlichung prüfen, ob die neue Fassung im Repository sichtbar ist. Die letzte Version und offene Fragen in der Antwort nennen. Änderungen an dieser gemeinsamen Arbeitsanweisung nur hier pflegen. Claude Code importiert diese Datei über `CLAUDE.md`.
- In GitHub nur freigegebene technische Erkenntnisse und Quellen veröffentlichen. Private Originalfotos, persönliche Angaben, lokale Standdateien und Zugangs- oder Seriennummern gehören nicht in dieses öffentliche Repository.

## Privates Archiv (sofern lokal vorhanden)

- `heating-system-record.md` enthält das ausführliche lokale Anlagenprotokoll. Die privaten Fotobelege liegen in `evidence/`, der lokale Bearbeitungsstand in `.agent/state.md`. Bei neuen Ablesungen oder bestätigten Änderungen diese Unterlagen und die öffentliche `README.md` zusammenhängend pflegen. Auf anderen Rechnern sind diese privaten Dateien nicht als Voraussetzung nötig.
