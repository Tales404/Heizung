# Bosch CW 400 – Hybridheizung: öffentliches Erfahrungs- und Einstellungsprotokoll

**Bestandsaufnahme vom 20.12.2026 · Betreiberprüfung am Gerät**

Diese Fallstudie erfasst den Vergleich früher dokumentierter Einstellungen mit einer Bestandsaufnahme am 20.12.2026 bei einer Anlage mit Bosch CW 400, zwei Heizkreisen und Wärmepumpe. Die früheren Werte dienen als Vergleichsstand. Das Datum der früheren Einstellung ist nicht überliefert. Die aktuellen Werte stammen unmittelbar aus den Anzeigen, sofern sie nicht ausdrücklich als offen markiert sind.

## Mit Claude und ChatGPT arbeiten

`README.md` ist das gemeinsame Protokoll. Die [Arbeitsanweisung für Agenten](AGENTS.md) beschreibt, wie neue Messwerte, Entscheidungen und Quellen nachvollziehbar eingetragen werden. [CLAUDE.md](CLAUDE.md) bindet dieselbe Anweisung für Claude Code ein.

**Startprompt für eine neue Unterhaltung:**

> Öffne das öffentliche Repository https://github.com/Tales404/Heizung und lies die aktuelle README.md sowie AGENTS.md. Nutze die dokumentierten Einstellungen als Ausgangspunkt für unsere Heizungsanalyse. Nenne die offenen Punkte und führe meine neuen Fotos oder Messwerte mit dem bisherigen Stand zusammen. Wenn ich eine Änderung im Repository beauftrage, aktualisiere die betroffenen Abschnitte samt Prüfprotokoll. Bei fehlenden Schreibrechten formuliere einen konkreten Änderungsvorschlag oder eröffne nach Möglichkeit einen Pull Request über einen Fork.

In Claude Code und Codex kann das Repository ausgecheckt bzw. als Projekt geöffnet werden. In ChatGPT oder Claude im Browser lässt sich je nach verfügbarem GitHub-Zugang der Repository-Link direkt lesen. Falls der Agent den Link nicht öffnen kann, die beiden Markdown-Dateien herunterladen und der Unterhaltung beifügen.

Das öffentliche Repository ist lesbar. Für direkte gemeinsame Commits benötigt der jeweilige GitHub-Account Schreibrechte und gegebenenfalls eine Freigabe in seiner eigenen Agentenverbindung. Über Forks und Pull Requests können auch Beiträge ohne direkten Schreibzugriff vorgeschlagen werden. [GitHub – Zusammenarbeit mit Pull Requests](https://docs.github.com/en/pull-requests/reference/pull-requests)

Referenzen zur Projektanbindung: [OpenAI – AGENTS.md in Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex), [Anthropic – gemeinsame Projektanweisungen](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools).

## 1. Ergebnis und offene Entscheidungen

Es wurden sechs Unterschiede bei gespeicherten Einstellungen festgestellt. Die Heizkurven und Heizzeitprogramme beider Heizkreise entsprechen dem früheren Stand. Die Wärmepumpe ist im Bosch-Hybridsystem eingebunden und wurde im Infomenü als aktiver Wärmeerzeuger ausgewiesen.

| Bereich | Einstellung | Früher | Am 20.12.2026 abgelesen |
|---|---|---|---|
| Heizkörper | Raum-Sollwert Heizen | 22 °C | **23 °C** |
| Heizkörper | Reduzierter Betrieb unter | 7 °C | **2 °C** |
| Warmwasser | Normaltemperatur | 56 °C | **54 °C** |
| Warmwasser | Reduzierte Temperatur | 52 °C | **50 °C** |
| Warmwasser | Betriebsart | Immer an – Warmwasser | **Eigenes Zeitprogramm** |
| Warmwasser | Thermische Desinfektion, Start | Automatisch | **Manuell** |

Die Ursache, der Zeitpunkt und die Person, die die Einstellungen verändert hat, sind unbekannt. Die Unterschiede ergeben sich aus dem Abgleich mit der früheren Zusammenfassung. Die sechs abweichenden Werte wurden beim heutigen Ablesen noch nicht korrigiert. Beim Heizkörperkreis wurde im Gespräch die Rückkehr zum Automatikbetrieb angeleitet, danach zeigte die Standardanzeige `HK1: auto`.

**Noch zu erheben**

- Hybrid: Regelungsstrategie, Bivalenztemperatur (falls verfügbar), weitere Umschalt- und Sperrbedingungen sowie Steuerungsmodul.
- Das tatsächlich gespeicherte Warmwasser-Zeitprogramm und die Zirkulationszeiten einschließlich des Wochenendes.
- Bei Bedarf Trinkwarmwasserspeicher (Modell, Volumen), Temperatur am Speicherausgang und Zirkulationsrücklauf, Anlagengröße und Nutzungsart, um die Trinkwasserhygiene zu beurteilen.
- Bei erneuter Auffälligkeit: Diagnose der tatsächlichen Wärmepumpenleistung, Vor- und Rücklauf und etwaiger Störungen.

## 2. Aufbau der Anlage

| Komponente | Nachgewiesener Zustand |
|---|---|
| Systemregler | Bosch CW 400, installiert am Heizkessel |
| Konventioneller Wärmeerzeuger | Heizkessel mit Brenner. Genaue Typbezeichnung und Brennstoff noch zu dokumentieren. |
| Zweiter Wärmeerzeuger | Wärmepumpe, über das Hybridsystem im CW 400 erkennbar. Genaue Typbezeichnung noch zu dokumentieren. |
| Heizkreis 1 (HK1) | Anzeigename „Heizkörper“, am Kessel installiert, Heizsystem Heizkörper |
| Heizkreis 2 (HK2) | Anzeigename „Fußboden“, über Heizkreismodul installiert, Heizsystem Fußbodenheizung mit Mischer |
| Regelungsart beider HK | `A. Fußp.` (außentemperaturgeführt mit Fußpunkt) |
| Bedieneinheit beider HK | CW 400 |
| Gemessene Raumtemperatur | Beide Info-/Monitoranzeigen `----` (kein Messwert am Regler verfügbar) |
| Warmwasser | Temperaturstufen, eigenes Zeitprogramm, thermische Desinfektion und Zirkulationsfunktion im Regler verfügbar |

## 3. Heizkreis 1 – Heizkörper

| Einstellung | Früher | Stand 20.12.2026 | Ergebnis |
|---|---|---|---|
| Raum-Sollwert Heizen | 22 °C | 23 °C | Abweichung +1 K |
| Raum-Sollwert Absenken | 19 °C (18 °C war im alten Text als mögliche spätere Änderung erwähnt) | 19 °C | Entspricht Hauptwert der Referenz |
| Absenkart | Außentemperaturschwelle | Außen | Entspricht |
| Reduzierter Betrieb unter | 7 °C | 2 °C | Abweichung −5 K |
| Durchheizen unter | Aus | Aus | Entspricht |
| Heizkurve – Fußpunkt | 35 °C | 35 °C | Entspricht |
| Heizkurve – Endpunkt | 70 °C | 70 °C | Entspricht |
| Maximale Vorlauftemperatur | 70 °C | 70 °C | Entspricht |
| Raumeinfluss | Aus | Aus | Entspricht |
| Schnellaufheizung | Aus | Aus | Entspricht |
| Raumtemperatur-Offset | — | 0 K | Ergänzend erfasst |
| Frostschutz | Außen | Außen | Entspricht |
| Frostschutz-Grenztemperatur | — | Offen | Kein Fotowert |
| Zeitprogramm | 05:00–22:30 | Mo–So 05:00 Heizen / 22:30 Absenken | Entspricht, Wochenendzeiten bestätigt |
| Art des Zeitprogramms | — | Niveaus (Temperaturstufen), Programm 1 aktiv | Ergänzend erfasst |

**Auswirkung der beiden Abweichungen:** Die höhere eingestellte Raumtemperatur beeinflusst über die witterungsgeführte Heizkurve den benötigten Vorlauf. Die geänderte Außentemperaturschwelle führt in der Absenkphase bei gedämpften Außentemperaturen zwischen 2 und 7 °C tendenziell zu einer Heizpause, wo zuvor reduzierter Heizbetrieb vorgesehen war. Frostschutz bleibt separat eingestellt. Die gedämpfte Außentemperatur kann vom Momentanwert abweichen. [Bosch-Installationsanleitung CW 400, Abschnitte Heizkurve und Absenkarten](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854423.pdf)

## 4. Heizkreis 2 – Fußbodenheizung

| Einstellung | Früher | Stand 20.12.2026 | Ergebnis |
|---|---|---|---|
| Raum-Sollwert Heizen | 22 °C | 22 °C | Entspricht |
| Raum-Sollwert Absenken | 21,5 °C | 21,5 °C | Entspricht |
| Absenkart | Reduzierter Betrieb | Red. | Entspricht |
| Durchheizen unter | Aus | Aus | Entspricht |
| Heizkurve – Fußpunkt | 30 °C | 30 °C | Entspricht |
| Heizkurve – Endpunkt | 45 °C | 45 °C | Entspricht |
| Maximale Vorlauftemperatur | 45 °C | 45 °C | Entspricht |
| Frostschutz | Außen | Außen | Entspricht |
| Frostschutz-Grenztemperatur | 5 °C | 5 °C | Entspricht |
| Zeitprogramm | 05:00–23:00 | Mo–So 05:00 Heizen / 23:00 Absenken | Entspricht, Wochenendzeiten bestätigt |
| Art des Zeitprogramms | — | Niveaus, Programm 1 aktiv | Ergänzend erfasst |
| Raumeinfluss | — | Aus | Ergänzend erfasst |
| Raumtemperatur-Offset | — | 0 K | Ergänzend erfasst |
| Schnellaufheizung | — | Offen | Kein Fotowert |
| Mischer | — | Ja | Ergänzend erfasst |
| Mischerlaufzeit | — | 140 s | Ergänzend erfasst |
| Mischeranhebung | — | 5 K | Ergänzend erfasst |
| Warmwasservorrang | — | Ja | Ergänzend erfasst |
| Sichtbar in Standardanzeige | — | Ja | Ergänzend erfasst |

Alle dokumentierten früheren Werte der Fußbodenheizung wurden bestätigt. Der Soll-Grenzwert von 45 °C wurde abgelesen. Die hydraulische und bauliche Eignung der Anlage für diese Grenze wurde im Rahmen der Sichtprüfung nicht ermittelt.

## 5. Warmwasser und Zirkulation

| Einstellung | Früher | Stand 20.12.2026 | Ergebnis |
|---|---|---|---|
| Warmwasser | 56 °C | 54 °C | Abweichung −2 K |
| Warmwasser reduziert | 52 °C | 50 °C | Abweichung −2 K |
| Betriebsart Warmwasser | Immer an – Warmwasser | Eigenes Zeitprogramm (`Eigen.`) | Abweichung |
| Warmwasser-Zeitprogramm | Kein eigenes Programm aktiv laut Referenz | Schaltzeiten noch nicht abgelesen | Offen |
| Thermische Desinfektion – Start | Automatisch | Manuell (`Man.`) | Abweichung |
| Desinfektionstemperatur | 70 °C | 70 °C | Entspricht |
| Desinfektionstag/-zeit | Dienstag, 02:00 Uhr | In manueller Einstellung nicht sichtbar | Offen, Automatik am Regler nicht aktiv |
| Zirkulation – Betriebsart | Eigenes Zeitprogramm | Eigenes Zeitprogramm | Entspricht |
| Zirkulation – Einschalthäufigkeit | 3/h | 3/h | Entspricht |
| Zirkulation – Schaltzeiten | Mo–Fr 05:00–24:00 Uhr, laut alter Zusammenfassung noch nicht gekürzt | Noch nicht abgelesen | Offen, Wochenende bisher unbekannt |

Die Bedienungsanleitung beschreibt eine Pumpentaktung von jeweils drei Minuten pro Einschaltung. Bei 3/h entspricht das bis zu neun Minuten pro Stunde innerhalb der freigegebenen Zeitfenster. Das gespeicherte Programm muss für die tatsächlichen Zeitfenster noch angesehen werden. Der manuelle Desinfektionsmodus am CW 400 allein belegt nicht, wann zuletzt eine thermische Desinfektion erfolgte oder ob sie ggf. zusätzlich im Wärmeerzeuger konfiguriert ist. [Bosch-Bedienungsanleitung, Warmwasser/Zirkulation und thermische Desinfektion](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854422.pdf#page=22)

**Trinkwasserhygiene und Temperaturentscheidung:** Bei zentraler Trinkwassererwärmung mit Zirkulation empfiehlt der DVGW 60 °C am Ausgang und 55 °C im Zirkulationssystem. Eine regelmäßige Aufheizung auf 70 °C ersetzt keine hygienisch geeignete Dauerbetriebsweise. Der passende Betrieb hängt auch von der konkreten Trinkwasserinstallation ab. Vor einer Festlegung der Einstellungen ist die Anlage zu beurteilen. Bei 70 °C besteht Verbrühungsgefahr. [DVGW – Vermeidung von Legionellen](https://www.dvgw.de/themen/wasser/wasserqualitaet/vermeidung-von-legionellen-im-trinkwasser), [DVGW – Zentraler Trinkwassererwärmer und Zirkulation](https://www.dvgw.de/themen/wasser/verbraucherinformationen/trinkwasser-installation/heizungsraum), [Bosch-Bedienungsanleitung, Sicherheitshinweise](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854422.pdf#page=3)

## 6. Betriebszustände bei der Prüfung

Die folgenden Angaben sind Momentaufnahmen. Die Vorlauftemperaturen und Statusanzeigen können sich während eines Heiztakts, nach Speicherladung oder bei Umschaltungen zwischen den Wärmeerzeugern ändern.

| Zeitpunkt / Anzeige | Heizkörper | Fußbodenheizung | Zusatzangaben |
|---|---|---|---|
| 14:57 Uhr, Startanzeige | — | — | Wärmeerzeuger-Vorlauf 64,0 °C, außen 7,0 °C, HK1 auto/Heizen, Brenner- und Warmwassersymbol sichtbar. Vorheriges Foto 63,5 °C. |
| Info, kurz danach | Ist-Vorlauf 65,7 °C, Raum-Soll 23 °C, Heizen | Ist-Vorlauf 38,3 °C, Raum-Soll 22 °C, Heizen | Kein Raum-Istwert bei beiden |
| Diagnose, später | Vorlauf-Soll 57,0 °C, Vorlauf-Ist 59,6 → 59,4 °C, Raum-Soll 23 °C | Vorlauf-Soll 40,0 °C, Vorlauf-Ist 33,1 °C, Raum-Soll 22 °C | Beide HK-Pumpen Ein |
| Diagnose, Status | Vorlaufstatus Heizen, Raum-Sollstatus `Man.beg` | Vorlauf- und Raum-Sollstatus Heizen, Pumpenstatus `Wär.Anf.`, Mischerposition 21 % | `Man.beg` laut Anleitung zeitlich begrenzter manueller Betrieb. Der Grund und Beginn der Übersteuerung sind unbekannt. |
| 15:08 Uhr, nach Automatik-Anleitung | HK1 auto/Heizen, 23 °C bis 22:30 | — | Wärmeerzeuger-Vorlauf 56,0 °C, außen 6,5 °C, `B` sichtbar |

Der angezeigte Vorlauf-Sollwert von 57 °C beim Heizkörperkreis ist die Momentananforderung des Reglers. Die frühere Ist-Messung von 65,7 °C liegt darüber, wurde aber zu einem anderen Zeitpunkt aufgenommen. Damit ist die genaue Ursache für den kurzzeitig höheren Wert noch nicht belegt. Bosch beschreibt `B` als blockierten konventionellen Wärmeerzeuger, beispielsweise durch ein Hybridmodul. Das Zeichen allein erlaubt keine Messung der tatsächlichen Kompressorleistung. [Bosch-Bedienungsanleitung, Displaysymbole](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854422.pdf#page=6), [Bosch-Installationsanleitung, Monitorwerte](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854423.pdf#page=28)

## 7. Wärmepumpe und Hybridbetrieb

### Status am 20.12.2026

| Info → Hybridsystem | Anzeige |
|---|---|
| Aktiver Wärmeerzeuger | Wärmep. (Wärmepumpe) |
| Kompressor aus, zu kalt | Nein |
| Kompressor aus, zu warm | Nein |
| Max. Temp. erreicht | Nein |
| Aufwärmphase | Nein |
| Eingänge – Smart Grid | Mode 2 |

Der CW 400 erkennt das Hybridsystem und weist die Wärmepumpe als aktiven Wärmeerzeuger aus. Bei Bosch-Hybridmodulen der dokumentierten MH-200-Familie bedeutet Smart Grid Mode 2 Normalbetrieb entsprechend der gewählten Regelungsstrategie, ohne aktuelle Smart-Grid-Sperre. Der genaue Modultyp ist noch offen. Daraus und aus der Statusansicht folgt eine Auswahl/Freigabe in der Regelung. Eine längerfristige Laufzeitentwicklung oder momentane elektrische Kompressorleistung wurde noch nicht gemessen. [Bosch MH 200, Smart-Grid-Zustände](https://bosch-de-de.boschhc-documents.com/download/file/file/6721826270.pdf#page=5)

### Zählerstände, Stichtag 20.12.2026

| Wert | Gesamt | Heizen | Warmwasser |
|---|---:|---:|---:|
| Betriebsstunden Kompressor | 7.766* | 6.687 h | 1.079 h |
| Anzahl Starts | 10.388* | 9.616 | 772 |
| Energieverbrauch | 18.855 kWh | 15.806 kWh | 3.049 kWh |
| Abgegebene Energie | 45.661 kWh | 38.402 kWh | 7.259 kWh |
| Arbeitszahl laut Display | 2,4 | 2,4 | 2,4 |
| Quotient Wärme/Energieverbrauch* | 2,42 | 2,43 | 2,38 |

\* Summen der Stunden/Starts und Quotienten sind aus den angezeigten Werten berechnet. Der Bezugsbeginn der Zähler ist unbekannt. Die Arbeitszahl bezieht sich auf den vom Regler erfassten kumulierten Zeitraum. Ob es sich um ein vollständiges Kalenderjahr handelt, ist unbekannt. Die Art der Messung oder Schätzung muss anhand des konkreten Hybridmoduls geprüft werden. Die Daten lassen sich bei einer späteren Ablesung direkt vergleichen.

### Noch zu prüfen – Hybridsteuerung

| Einstellung / Diagnose | Stand |
|---|---|
| Regelungsstrategie (z. B. Außentemperatur alternativ/parallel, Wärmepumpe bevorzugt, nur Kessel – abhängig vom Modul) | Offen |
| Bivalenztemperatur | Offen, sofern die gewählte Strategie diesen Punkt anbietet |
| Geräuscharmer Betrieb und mögliche WP-Abschaltzeiten | Offen |
| Warmwasserkomfort (Eco/Komfort, falls vorhanden) | Offen |
| Wärmepumpenleistung, Vor-/Rücklauf, Freigaben, ggf. Störungen | Offen |
| Energetische/wirtschaftliche Umschaltbedingungen und Tarife, sofern die Regelung diese verwendet | Offen |

Die konkrete Regelungsstrategie ist entscheidend für die Zusammenarbeit von Wärmepumpe und Kessel. Die Bivalenztemperatur bezeichnet bei den außentemperaturabhängigen Strategien den Umschalt- bzw. Zuschaltpunkt des konventionellen Wärmeerzeugers. Die genaue Auswahl hängt von Gerät, Modultyp und Anlagenkonfiguration ab. [Bosch MH 200, Bivalenztemperatur und Regelungsstrategie](https://bosch-de-de.boschhc-documents.com/download/file/file/6721826270.pdf#page=4)

## 8. Wiederfinden der Einstellungen am Gerät

Der Drehknopf dient zum Navigieren (drehen) und Öffnen bzw. Bestätigen (drücken). Der Zurück-Pfeil führt in die übergeordnete Ebene.

| Prüfung | Menüpfad |
|---|---|
| Aktive Raum- und Vorlaufwerte | Startanzeige → info → Heizung → Heizkörper/Fußboden |
| Gespeicherte Raumtemperaturen | menu (kurz) → Heizung → jeweiliger Heizkreis → Temperatureinstellungen |
| Zeitprogramme | menu → Heizung → jeweiliger Heizkreis → Zeitprogramm → aktives Programm → Mein Zeitprogramm 1 |
| Heizkurve, Absenkart, Frostschutz | Startanzeige → menu (ca. 3 s) → Einstellungen Heizung → Heizkreis 1/2 → Heizkurve einstellen bzw. weitere Einträge |
| Soll-/Ist-Vorlauf und Pumpenstatus | Servicemenü → Diagnose → Monitorwerte → Heizkreis 1/2 |
| Warmwasser | menu → Warmwasser → Temperatureinstellungen, Zeitprogramm, Thermische Desinfektion |
| Zirkulation | menu → Warmwasser → Zirkulation → Mein Zirkulations-Zeitpr. |
| Hybridstatus und Zähler | Startanzeige → info → Hybridsystem → Wärmepumpenstatus, Betriebsdaten, Energieverbrauch, Abgegebene Energie, Arbeitszahl, Eingänge |
| Hybridstrategie | Servicemenü → Einstellungen Hybrid |
| Weitere Hybridwerte und Störungen | Servicemenü → Diagnose → Monitorwerte → Hybrid/Wärmepumpe (wenn verfügbar) bzw. Störungsanzeigen |

Die angezeigten Menüeinträge hängen von den eingebundenen Komponenten und Softwareversionen ab. Die Prüfung erfolgt durch Ablesen der Anzeigen. Inbetriebnahme, Konfigurationsassistent, Reset und Funktionstests können die Anlage verändern und waren für diese Bestandsaufnahme nicht erforderlich.

## 9. Änderungs- und Prüfprotokoll

| Datum | Ereignis | Ergebnis |
|---|---|---|
| Unbekannt | Früherer Agentenstand aus Screenshots | Vergleichsgrundlage für Heizkreis 1, Heizkreis 2, Warmwasser und Zirkulation |
| 20.12.2026 | Vergleich der Raumtemperaturen, Heizkurven, Absenkung, Zeitprogramme | Zwei gespeicherte Abweichungen am Heizkörperkreis, alle früher dokumentierten Fußbodenwerte bestätigt |
| 20.12.2026 | Diagnose beider Heizkreise | Livewerte erfasst, `Man.beg` beim Heizkörperkreis gesehen |
| 20.12.2026 | Automatikbetrieb am HK1 überprüft | Danach `HK1: auto` auf dem Display fotografiert |
| 20.12.2026 | Warmwasser und Zirkulation verglichen | Vier gespeicherte Abweichungen, die Zeitfenster sind noch offen |
| 20.12.2026 | Hybrid-Infomenü geprüft | Wärmepumpe als aktiver Wärmeerzeuger ausgewiesen, Zählerstände dokumentiert |
| 20.12.2026 | Aktuelle Dokumentation angelegt | Noch keine Korrektur der sechs gespeicherten Unterschiede bestätigt |

Bei späteren Änderungen Datum, vorherigen Wert, neuen Wert, Grund und anschließenden Fotobeleg in diesem Protokoll ergänzen. Zählerstände für Strom, Wärme und Betriebsstunden mit ihrem Ablesedatum aufnehmen. Für einen späteren Vergleich sollten sie möglichst denselben Berichtszeitraum abdecken.

## 10. Technische Quellen

Hersteller- und fachliche Quellen, konsultiert am 20.12.2026:

- [Bosch CW 400 – Bedienungsanleitung 6721854422 (01/2021)](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854422.pdf).
- [Bosch CW 400 – Installationsanleitung 6721854423 (01/2021)](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854423.pdf).
- [Bosch MH 200 – Modul für Hybridsysteme, Installationsanleitung 6721826270 (08/2020)](https://bosch-de-de.boschhc-documents.com/download/file/file/6721826270.pdf), als Referenz für mögliche Hybridmenüs und Smart Grid. Der konkrete Modultyp der Anlage ist noch nicht ermittelt.
- [DVGW – Legionellen im Trinkwasser](https://www.dvgw.de/themen/wasser/wasserqualitaet/vermeidung-von-legionellen-im-trinkwasser) und [Information zum Heizungsraum](https://www.dvgw.de/themen/wasser/verbraucherinformationen/trinkwasser-installation/heizungsraum).
