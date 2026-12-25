# Bosch CW 400 – Hybridheizung: öffentliches Erfahrungs- und Einstellungsprotokoll

**Aktuelle Einstellungen vom 25.12.2026 · vom Betreiber bestätigt**

| Heizkreis | Heizen | Absenken | Nachtbetrieb |
|---|---|---|---|
| [HK1 Heizkörper](#3-heizkreis-1--heizkörper) | 23 °C | 19 °C | 22:30–05:00 Uhr, reduzierter Betrieb unter **7 °C** gedämpfter Außentemperatur |
| [HK2 Fußbodenheizung](#4-heizkreis-2--fußbodenheizung) | 23 °C | **21 °C** | 23:00–05:00 Uhr, reduzierter Betrieb |

Die beiden Änderungen vom 25.12.2026 gelten bis zur nächsten bestätigten Änderung. Die übrigen Werte und Schaltzeiten stammen aus dem letzten Abgleich. Der Stand vom 20.12.2026 bleibt als Vergleich erhalten.

Diese Fallstudie erfasst den Vergleich früher dokumentierter Einstellungen mit einer Bestandsaufnahme am 20.12.2026 bei einer Anlage mit Bosch CW 400, zwei Heizkreisen und Wärmepumpe. Die früheren Werte dienen als Vergleichsstand. Das Datum der früheren Einstellung ist nicht überliefert. Die Bestandsaufnahme vom 20.12.2026 beruht auf Geräteanzeigen. Spätere Betreiberangaben sind separat datiert.

## Mit Claude und ChatGPT arbeiten

`README.md` ist das gemeinsame Protokoll. Die [Arbeitsanweisung für Agenten](AGENTS.md) beschreibt, wie neue Messwerte, Entscheidungen und Quellen nachvollziehbar eingetragen werden. [CLAUDE.md](CLAUDE.md) bindet dieselbe Anweisung für Claude Code ein.

**Startprompt für eine neue Unterhaltung:**

> Öffne das öffentliche Repository https://github.com/Tales404/Heizung und lies die aktuelle README.md sowie AGENTS.md. Nutze die dokumentierten Einstellungen als Ausgangspunkt für unsere Heizungsanalyse. Nenne die offenen Punkte und führe meine neuen Fotos oder Messwerte mit dem bisherigen Stand zusammen. Wenn ich eine Änderung im Repository beauftrage, aktualisiere die betroffenen Abschnitte samt Prüfprotokoll. Bei fehlenden Schreibrechten formuliere einen konkreten Änderungsvorschlag oder eröffne nach Möglichkeit einen Pull Request über einen Fork.

In Claude Code und Codex kann das Repository ausgecheckt bzw. als Projekt geöffnet werden. In ChatGPT oder Claude im Browser lässt sich je nach verfügbarem GitHub-Zugang der Repository-Link direkt lesen. Falls der Agent den Link nicht öffnen kann, die beiden Markdown-Dateien herunterladen und der Unterhaltung beifügen.

Das öffentliche Repository ist lesbar. Für direkte gemeinsame Commits benötigt der jeweilige GitHub-Account Schreibrechte und gegebenenfalls eine Freigabe in seiner eigenen Agentenverbindung. Über Forks und Pull Requests können auch Beiträge ohne direkten Schreibzugriff vorgeschlagen werden. [GitHub – Zusammenarbeit mit Pull Requests](https://docs.github.com/en/pull-requests/reference/pull-requests)

Referenzen zur Projektanbindung: [OpenAI – AGENTS.md in Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex), [Anthropic – gemeinsame Projektanweisungen](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools).

## 1. Ergebnis und offene Entscheidungen

Am 20.12.2026 wurden sechs Unterschiede bei gespeicherten Einstellungen festgestellt. Die Außentemperaturschwelle für HK1 entspricht seit dem 25.12. wieder der Referenz. Die Änderungen an HK2 sind in Abschnitt 4 dokumentiert. Die Heizkurven und Heizzeitprogramme beider Heizkreise entsprechen dem früheren Stand. Die Wärmepumpe ist im Bosch-Hybridsystem eingebunden und wurde im Infomenü als aktiver Wärmeerzeuger ausgewiesen.

| Bereich | Einstellung | Früher | Am 20.12.2026 abgelesen |
|---|---|---|---|
| Heizkörper | Raum-Sollwert Heizen | 22 °C | **23 °C** |
| Heizkörper | Reduzierter Betrieb unter | 7 °C | **2 °C** |
| Warmwasser | Normaltemperatur | 56 °C | **54 °C** |
| Warmwasser | Reduzierte Temperatur | 52 °C | **50 °C** |
| Warmwasser | Betriebsart | Immer an – Warmwasser | **Eigenes Zeitprogramm** |
| Warmwasser | Thermische Desinfektion, Start | Automatisch | **Manuell** |

Die Ursache, der Zeitpunkt und die Person, die die Einstellungen verändert hat, sind unbekannt. Die Unterschiede ergeben sich aus dem Abgleich mit der früheren Zusammenfassung. Die sechs abweichenden Werte wurden beim Ablesen am 20.12.2026 noch nicht korrigiert. Beim Heizkörperkreis wurde im Gespräch die Rückkehr zum Automatikbetrieb angeleitet, danach zeigte die Standardanzeige `HK1: auto`.

**Noch zu erheben**

- Hybrid: Modultyp und tatsächlichen Parallelbetrieb prüfen. Am 24.12.2026 abgelesen: parallel, Bivalenztemperatur 10 °C, Warmwasser Komfort, geräuscharmer Betrieb aus (Abschnitt 7).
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

### Aktuelle Nachtschwelle vom 25.12.2026

Der Betreiber bestätigt die Rückkehr zur ursprünglichen Einstellung **„Reduzierter Betrieb unter 7 °C“**. Am 20.12. waren 2 °C fotografiert. Den am 24.12. vereinbarten Zwischenschritt auf 5 °C hat der Betreiber am 25.12. rückblickend bestätigt. Das genaue Umschaltdatum auf 5 °C ist unbekannt.

Die Schwelle gilt für Heizkreis 1 täglich von **22:30 bis 05:00 Uhr** im Automatikbetrieb. Für den Vergleich zählt die gedämpfte Außentemperatur.

| Gedämpfte Außentemperatur nachts | 2 °C am 20.12. | 5 °C zwischenzeitlich | 7 °C ab 25.12. |
|---|---|---|---|
| Unter 2 °C | Reduziert | Reduziert | Reduziert |
| Zwischen 2 und 5 °C | Heizpause | Reduziert | Reduziert |
| Zwischen 5 und 7 °C | Heizpause | Heizpause | **Reduziert** |
| Über 7 °C | Heizpause | Heizpause | Heizpause |

Im Vergleich zur 5-Grad-Einstellung können die Heizkörper jetzt auch zwischen 5 und 7 °C nachts mit einem Raumsollwert von 19 °C weiterheizen. Tagsüber gilt von 05:00 bis 22:30 Uhr der Heizwert 23 °C. Frostschutz und Bivalenztemperatur (10 °C) sind eigenständige Einstellungen. [Bosch CW 400, Absenkarten, Seite 21](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854423.pdf#page=21)

### Bestandsaufnahme vom 20.12.2026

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

**Auswirkung zum Ablesezeitpunkt am 20.12.2026:** Die höhere eingestellte Raumtemperatur beeinflusst über die witterungsgeführte Heizkurve den benötigten Vorlauf. Die geänderte Außentemperaturschwelle führt in der Absenkphase bei gedämpften Außentemperaturen zwischen 2 und 7 °C tendenziell zu einer Heizpause, wo zuvor reduzierter Heizbetrieb vorgesehen war. Frostschutz bleibt separat eingestellt. Die gedämpfte Außentemperatur kann vom Momentanwert abweichen. [Bosch-Installationsanleitung CW 400, Abschnitte Heizkurve und Absenkarten](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854423.pdf)

## 4. Heizkreis 2 – Fußbodenheizung

### Aktueller Test ab 25.12.2026

Der Betreiber hat den Raumsollwert für die Nacht am 25.12. von 20 auf **21 °C** angehoben. Der am 24.12. bestätigte Test mit 23/20 °C ist damit beendet.

Der Betreiber bestätigt beide eingestellten Raumsollwerte am Bosch. Das Heizprogramm und die Heizkurve gelten laut letztem Abgleich weiter. Der Versuch soll zeigen, ob das Wohnzimmer mit Fliesenboden und großer Fensterfront tagsüber warm genug wird und wie stark es nachts auskühlt.

| Einstellung HK2 | Foto vom 20.12.2026 | Test ab 25.12.2026 |
|---|---|---|
| Heizen, Mo–So 05:00–23:00 | 22 °C | **23 °C** |
| Absenken, Mo–So 23:00–05:00 | 21,5 °C | **21 °C** |
| Fußpunkt / Endpunkt | 30 / 45 °C | 30 / 45 °C |
| Maximaler Vorlauf | 45 °C | 45 °C |
| Absenkart | Reduzierter Betrieb | Reduzierter Betrieb |

Die Differenz zwischen Heizen und Absenken beträgt jetzt 2 K. Am 24.12. waren es 3 K, am 20.12. waren es 0,5 K. Die tatsächliche nächtliche Abkühlung bleibt zu messen. Die diskutierte Variante 22,5 °C zum Heizen und 21,5 °C zum Absenken war ein Vorschlag. Der bestätigte Teststand bleibt auch nach dem ersten Testtag maßgeblich.

**Beobachtungen laut Betreiber.** Nach Heizbeginn gegen 10 Uhr stieg die Wohnzimmertemperatur zunächst auf 21,2 °C. Als bisherige Obergrenze wurden etwa 21,9 °C genannt. Der Boden fühlte sich lauwarm an. Die konkrete Einstellung am separaten Wandthermostat lag der Angabe zufolge bei 22 oder 23 °C. Der Bosch-Raumeinfluss war bei der Bestandsaufnahme aus. Der Sollwert am Regler verschiebt die Heizkurve, die tatsächliche Raumtemperatur kann davon abweichen.

| HK2 – Vorlauf | Wert | Quelle und Einordnung |
|---|---:|---|
| Heizen bei 22 °C Raumsoll | 41 °C Soll | Ausgangswert laut Betreiber |
| Heizen bei 23 °C Raumsoll | 43 °C Soll | Gemeldeter Anstieg um 2 K |
| Während des Aufheizens | 41,0 → 41,5 → 41,6 °C | Ansteigende Anzeige laut Betreiber, als Vorlauf-Ist interpretiert |
| Früherer Test vom 24.12. mit 20 °C Absenksoll | **ca. 37 °C Soll** | Unbestätigte Schätzung bei gleicher gedämpfter Außentemperatur und gleicher Wirkung je Grad. Rechnung 43 − (23 − 20) × 2 = 37 °C. |

Für den aktuellen Absenksollwert von 21 °C steht die Ablesung des Nachtvorlaufs aus. Die frühere 37-°C-Schätzung bezog sich allein auf 20 °C Raumsoll und beruhte auf einem einzigen beobachteten Temperaturschritt. Außentemperatur und tatsächlicher Nachtvorlauf zum Test fehlen. Die Heizkurve 30/45 °C allein liefert keinen festen Nachtwert.

**Zwischenablesung am 24.12.2026.** Der CW 400 zeigte im Heizbetrieb bei 23 °C Raumsoll einen Vorlauf-Sollwert von 0 °C und 38 °C Ist. Das Folgefoto belegt Warmwasservorrang (WW-Vor.), Pumpe aus und Mischer 0 %. Diese Heizpause ist getrennt von der Nachtabsenkung zu bewerten. [Bosch CW 400, Pumpenstatus auf Seite 28](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854423.pdf#page=28)

**Auswertung beim nächsten Ablesen**

1. Nach 23 Uhr unter Servicemenü → Diagnose → Monitorwerte → Heizkreis 2 den Status „Absenken“, den Raum-Sollwert 21 °C sowie Vorlauf-Soll und Vorlauf-Ist prüfen. Uhrzeit und Außentemperatur mit erfassen.
2. Wohnzimmer- und Außentemperatur kurz vor 05:00 Uhr, gegen 10 Uhr und am späten Nachmittag vergleichen. Dazu den Sollwert am Wandthermostat und die Temperaturen der übrigen Räume mit Fußbodenheizung aufschreiben.
3. Bleibt allein das Wohnzimmer bei anhaltender Wärmeanforderung zu kühl, die Durchflüsse der Wohnzimmerkreise in l/min, Vor- und Rücklauf am Verteiler sowie die Fliesentemperatur in der Raummitte und vor der Fensterfront erfassen. Ob die Heizkurve angepasst werden sollte, bleibt bis zum Vergleich offen.

### Frühere Bestandsaufnahme vom 20.12.2026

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

Am 20.12.2026 stimmten die abgelesenen Werte mit den früher dokumentierten Einstellungen überein. Der Soll-Grenzwert von 45 °C wurde abgelesen. Die hydraulische und bauliche Eignung der Anlage für diese Grenze wurde im Rahmen der Sichtprüfung nicht ermittelt.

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

### Hybridsteuerung am 24.12.2026

Quelle ist das Foto des CW 400 unter **Servicemenü → Einstellungen Hybrid**. Es zeigt die gesamte Übersicht. Für frühere Hybridwerte fehlt ein Vergleichsbeleg.

| Einstellung / Diagnose | Stand |
|---|---|
| Regelungsstrategie | **parallel** |
| Bivalenztemperatur | **10 °C** |
| Geräuscharmer Betrieb | **Aus** laut Foto vom 24.12.2026. Keine Start- oder Endzeit eingeblendet. |
| Warmwasser | **Komfort** |
| Hybridmodul | Typ noch zu bestätigen. Die folgenden Funktionsbeschreibungen beziehen sich auf das Bosch MH 200. |
| Tatsächlicher Parallelbetrieb | Gleichzeitiger Betrieb von Kompressor und Brenner zum Ablesezeitpunkt offen. |
| Wärmepumpenleistung, Vor-/Rücklauf, Freigaben, ggf. Störungen | Offen |
| Energetische/wirtschaftliche Umschaltbedingungen und Tarife, sofern die Regelung diese verwendet | Offen |

**Raumheizung.** Oberhalb von 10 °C Außentemperatur übernimmt im regulären Parallelbetrieb die Wärmepumpe allein. Unterhalb von 10 °C kann der Kessel unterstützen, wenn die Wärmepumpe den Bedarf länger als eine halbe Stunde nicht deckt. Kann sie die geforderte Vorlauftemperatur wegen ihrer Einsatzgrenzen nicht erreichen, kann der Kessel sofort hinzukommen. Bei der alternativen Strategie würde unterhalb der Schwelle der Kessel allein übernehmen. [Bosch MH 200, Seiten 3–4](https://bosch-de-de.boschhc-documents.com/download/file/file/6721826270.pdf#page=4)

**Warmwasser.** In der Kombination „parallel“ und „Komfort“ übernimmt laut Bosch MH 200 im Normalbetrieb der Kessel die Warmwasserbereitung unabhängig von der Bivalenztemperatur. Kesselbetrieb während einer Speicherladung ist daher mit aktiver Wärmepumpe für die Raumheizung vereinbar. [Bosch MH 200, Seiten 4 und 10](https://bosch-de-de.boschhc-documents.com/download/file/file/6721826270.pdf#page=10)

**Geräuscharmer Betrieb.** Die Anzeige „Betriebsart → Aus“ bezieht sich auf den geräuscharmen Betrieb. Die Wärmepumpe darf nach der Hybridstrategie arbeiten. Ob ihr Kompressor während der Aufnahme lief, bleibt offen. [Bosch MH 200, Seite 5](https://bosch-de-de.boschhc-documents.com/download/file/file/6721826270.pdf#page=5)

**Noch zu klären.** Für den Nachweis des gleichzeitigen Heizbetriebs möglichst zeitnah Kompressor- und Brennerstatus, Betriebszweck (Heizen oder Warmwasser), Außentemperatur und Vorlauf-Soll/Ist erfassen. Der frühere Hinweis auf einen Wechsel von alternativ zu parallel ist bislang unbelegt.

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
| 24.12.2026 | HK2 – Betreiber bestätigt laufenden Test im Wohnzimmer | Heizen 22 → 23 °C, Absenken 21,5 → 20 °C. Kurve 30/45 °C und maximaler Vorlauf 45 °C beibehalten. Gültig bis zur nächsten bestätigten Änderung. Nachtvorlauf noch offen. |
| 24.12.2026 | HK1 – Nachtabsenkung als Test vereinbart | „Reduzierter Betrieb unter“ von 2 auf 5 °C geplant, um die nächtliche Auskühlung zu verringern. Am 25.12. rückblickend bestätigt und durch 7 °C ersetzt. |
| 24.12.2026 | HK2 – Warmwasservorrang beobachtet | Vorlauf-Soll 0 °C, Ist 38 °C, Raumsoll 23 °C, Status Heizen. Folgefoto zeigt Pumpe aus, Pumpenstatus WW-Vor. und Mischer 0 %. Wiederanlauf nach der Speicherladung offen. |
| 24.12.2026 | Servicemenü → Einstellungen Hybrid abgelesen | Parallel, Bivalenztemperatur 10 °C, Warmwasser Komfort. Geräuscharmer Betrieb als Untermenü vorhanden. Erstablesung, keine Umstellung belegt. |
| 24.12.2026 | Hybrid → Geräuscharmer Betrieb geprüft | Betriebsart Aus. Keine zeitgesteuerte Drosselung oder Abschaltung der Wärmepumpe über diese Funktion. Erstablesung, keine Änderung vorgenommen. |
| 25.12.2026 | HK1 – Betreiber bestätigt Rückkehr zur ursprünglichen Außentemperaturschwelle | „Reduzierter Betrieb unter“ von 5 auf 7 °C. Der Betreiber bestätigt auch den Zwischenschritt von 2 auf 5 °C. |
| 25.12.2026 | HK2 – Betreiber bestätigt geringere Nachtabsenkung | Raumsollwert Absenken von 20 auf 21 °C. Heizen bleibt bei 23 °C. Die Differenz sinkt von 3 auf 2 K. |

Bei späteren Änderungen Datum, vorherigen Wert, neuen Wert, Grund und anschließenden Fotobeleg in diesem Protokoll ergänzen. Zählerstände für Strom, Wärme und Betriebsstunden mit ihrem Ablesedatum aufnehmen. Für einen späteren Vergleich sollten sie möglichst denselben Berichtszeitraum abdecken.

## 10. Technische Quellen

Hersteller- und fachliche Quellen, konsultiert am 20.12.2026:

- [Bosch CW 400 – Bedienungsanleitung 6721854422 (01/2021)](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854422.pdf).
- [Bosch CW 400 – Installationsanleitung 6721854423 (01/2021)](https://bosch-de-de.boschhc-documents.com/download/file/file/6721854423.pdf).
- [Bosch MH 200 – Modul für Hybridsysteme, Installationsanleitung 6721826270 (08/2020)](https://bosch-de-de.boschhc-documents.com/download/file/file/6721826270.pdf), als Referenz für mögliche Hybridmenüs und Smart Grid. Der konkrete Modultyp der Anlage ist noch nicht ermittelt.
- [DVGW – Legionellen im Trinkwasser](https://www.dvgw.de/themen/wasser/wasserqualitaet/vermeidung-von-legionellen-im-trinkwasser) und [Information zum Heizungsraum](https://www.dvgw.de/themen/wasser/verbraucherinformationen/trinkwasser-installation/heizungsraum).
