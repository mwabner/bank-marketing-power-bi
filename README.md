# Bank-Marketing mit Power BI und KNIME

> **English summary:** Team project (4 people), final project for the IHK certificate “Data Analyst”: analysis of 45,211 telephone marketing contacts of a Portuguese bank (UCI Bank Marketing dataset, CC BY 4.0). Power BI report with Power Query, a star schema, 15 DAX measures and four report pages; a KNIME workflow compares a decision tree and a logistic regression (ROC-AUC 0.671 vs. 0.674). Key finding: customers aged 60+ and customers with a previous successful campaign convert far more often (33.6 % and 64.7 % vs. 11.7 % overall). The models beat the baseline only slightly and miss most successful contacts (recall 18 %), which is documented openly. Report, KNIME workflow, data, presentation and documentation are included.

Analyse telefonischer Direktmarketing-Kampagnen einer portugiesischen Bank: Welche Kundensegmente und Kampagnenmerkmale hängen mit einem Abschluss zusammen, und lassen sich erfolgversprechende Kontakte vorab priorisieren?

## Auf einen Blick

| | |
|---|---|
| **Kontext** | Abschlussprojekt für die IHK-Prüfung **Data Analyst** in meiner Weiterbildung „Microsoft Power BI & KI-Integrationsmanagement (IHK)“, Stand 07.12.2026, Prüfung bestanden |
| **Team** | Henry Behr, Ludwig Valenti, Michael Wabner, Steffen Walter – alle Schritte gemeinsam erarbeitet |
| **Vorgehen** | agil: 4 User Stories, 7 Hypothesen, Definition of Done, 3 Projekttage |
| **Werkzeuge** | Excel, Power Query, Power BI Desktop, DAX, KNIME Analytics Platform |
| **Daten** | UCI Bank Marketing (`bank-full.csv`), 45.211 Vorgänge, 17 Merkmale, Lizenz CC BY 4.0 |
| **Ergebnis** | Power-BI-Bericht mit 4 Seiten, KNIME-Modellvergleich, Präsentation, 30-seitige Dokumentation |

## Fragestellung

Als fiktiver Auftraggeber dient das Marketingmanagement der Bank. Es möchte

1. den bisherigen Kampagnenerfolg bewerten,
2. Kundensegmente mit überdurchschnittlicher Abschlussquote erkennen,
3. verstehen, welche Kampagnenmerkmale mit Erfolg zusammenhängen, und
4. prüfen, ob sich Vorgänge mit vorab bekannten Merkmalen per Machine Learning priorisieren lassen.

## Umsetzung

**Power BI:** Datenaufbereitung in Excel und Power Query, ein Sternschema mit der Faktentabelle `Fact_Kampagne`, den Dimensionen `Dim_Kundenprofil`, `Dim_Historie` und einer Datumstabelle sowie 15 DAX-Measures (Abschlussquote, Vorgänge, Durchschnitt und Median von Gesprächsdauer und Kontostand u. a.). Ein Feldparameter erlaubt, das Vergleichsmerkmal im Bericht selbst zu wählen. Vier Berichtsseiten: Überblick, Kundensegmente, Kampagnenanalyse, Ergebnisse ML.

![Datenmodell](images/datenmodell.png)

**KNIME:** Zwei Merkmale, die schon vor dem Anruf bekannt sind (Altersgruppe und Ergebnis der Vorkampagne), sagen den Abschluss voraus. Aufteilung 80:20, stratifiziert (36.168 Trainings-, 9.043 Testvorgänge). Verglichen werden Entscheidungsbaum und logistische Regression gegen eine Baseline, die immer „kein Abschluss“ vorhersagt. Gesprächsdauer und Kontaktanzahl wurden bewusst ausgeschlossen, weil sie erst während oder nach dem Kontakt feststehen (Data Leakage).

![KNIME-Workflow](images/knime-workflow.svg)

## Ergebnisse

| Hypothese | Ergebnis | Bewertung |
|---|---|---|
| H1: Quote im letzten Jahr höher als im ersten | 5,05 % (2008) vs. 51,60 % (2010), Jahre rekonstruiert | deskriptiv gestützt |
| H2: Altersgruppe 60+ über dem Durchschnitt | 33,63 % vs. 11,70 % | deskriptiv gestützt |
| H3a: Quote sinkt mit mehr Kontakten | 14,60 % → 11,20 % → 8,63 % → 5,81 % | deskriptiv gestützt |
| H3b: früherer Erfolg erhöht die Quote | 64,73 % vs. 12,61 % nach früherem Misserfolg | deskriptiv gestützt |
| H3c: erfolgreiche Gespräche dauern länger | 537 vs. 221 Sekunden | deskriptiv gestützt |
| H4a: Modelle besser als Baseline | Accuracy 89,24 % vs. 88,30 %, Recall 18,43 % vs. 0 % | durch Testdaten gestützt |
| H4b: Logistische Regression sortiert besser | ROC-AUC 0,674 vs. 0,671 | numerisch gestützt, praktisch kein Unterschied |

Von 45.211 Vorgängen endeten 5.289 mit einem Abschluss (11,70 %). Die Altersgruppe 60+ hat die höchste Quote, die Gruppe 30–39 aber mit 1.913 die meisten Abschlüsse. Segmente sollten deshalb nach Quote **und** Volumen bewertet werden.

![KNIME-Modellvergleich](images/knime-modellvergleich.png)

Empfohlen wird der **Entscheidungsbaum**, weil seine Regeln nachvollziehbar sind. Er eignet sich zur Priorisierung, nicht zum Ausschluss: Bei der gewählten Einstellung erkennt er nur 195 von 1.058 tatsächlichen Abschlüssen im Testbestand.

## Einblicke in den Bericht

### Überblick
![Überblick: Vorgänge, Abschlüsse und Abschlussquote im Zeitverlauf](images/seite1-ueberblick.png)

### Kundenprofil
![Kundenprofil: Abschlussquote nach wählbarem Merkmal, hier Altersgruppe](images/seite2-kundenprofil.png)

### Kampagnenanalyse
![Kampagnenanalyse: Kontaktanzahl, Ergebnis der Vorkampagne, Gesprächsdauer](images/seite3-kampagnenanalyse.png)

### Ergebnisse Machine Learning
![Ergebnisse des KNIME-Modellvergleichs](images/seite4-machine-learning.png)

## Datenqualität und Grenzen

- **Keine Kunden-ID:** Ob eine Person mehrfach vorkommt, ist nicht feststellbar. Deshalb ist von „Vorgängen“ die Rede, und dieselbe Person kann sowohl in Trainings- als auch Testdaten stehen.
- **Jahr rekonstruiert:** Der Datensatz enthält nur Tag und Monat. Die Datei ist chronologisch sortiert; die Monatsfolge passt zum dokumentierten Zeitraum der Schwesterdatei (Mai 2008 bis November 2010). Die Jahre sind daher eine begründete Annahme, nicht bestätigt. H1 ist entsprechend vorsichtig zu lesen.
- **„unknown“ beibehalten:** Unbekannte Angaben in kategorialen Merkmalen wurden nicht entfernt, um Verzerrungen zu vermeiden.
- **Keine Kosten und Erträge:** Finanzielle Effekte lassen sich nicht beziffern.
- **Zusammenhang ist nicht Ursache:** Alle Vergleiche sind deskriptiv, ohne Signifikanztest.
- **Begrenzte Modellgüte:** ROC-AUC um 0,67, niedriger Recall; die Merkmale wurden am selben historischen Bestand ausgewählt. Vor einem Einsatz braucht es einen zeitlich nachgelagerten Test, und die Nutzung der Altersgruppe ist fachlich und rechtlich zu prüfen.

## Was ich dabei gelernt habe

- **Erst fragen, was zum Zeitpunkt der Entscheidung bekannt ist.** Erfolgreiche Gespräche dauern im Schnitt mehr als doppelt so lange – doch die Gesprächsdauer steht erst nach dem Anruf fest. Für eine Vorhersage ist sie wertlos. Diese Data-Leakage-Falle zu erkennen war die wichtigste Lektion des ML-Teils.
- **Accuracy allein täuscht.** Eine Baseline, die immer „nein“ sagt, erreicht schon 88,3 %. Aussagekräftig werden die Modelle erst über Recall, Precision und ROC-AUC.
- **Agil planen hilft auch in kurzen Projekten.** User Stories und vorab formulierte Hypothesen haben festgelegt, was der Bericht zeigen muss, und verhindert, dass wir uns in Visualisierungen verlieren.
- **Grenzen gehören ins Ergebnis.** Rekonstruierte Jahre, fehlende Kunden-ID und der niedrige Recall stehen gleichrangig neben den Erkenntnissen.

## Zusammenarbeit und persönlicher Beitrag

Das Projekt entstand in einem vierköpfigen Team; alle Projektschritte haben wir gemeinsam umgesetzt. Ich war an Datenaufbereitung, Datenmodell, DAX-Kennzahlen, Berichtsgestaltung, dem KNIME-Modellvergleich sowie Dokumentation und Präsentation beteiligt. Die Ergebnisse sind gemeinsame Teamleistungen.

## Projekt öffnen

| Datei | Öffnen mit |
|---|---|
| [`powerbi/bank-marketing.pbix`](powerbi/bank-marketing.pbix) | Power BI Desktop (kostenlos, Windows) |
| [`powerbi/bank-marketing.pbip`](powerbi/bank-marketing.pbip) | Power BI Desktop; Datenmodell, DAX und Berichtsseiten liegen als Textdateien und sind direkt auf GitHub lesbar, z. B. [die Measures](powerbi/bank-marketing.SemanticModel/definition/tables/_Measures.tmdl) |
| [`knime/bank-marketing-modellvergleich.knwf`](knime/bank-marketing-modellvergleich.knwf) | KNIME Analytics Platform (kostenlos, auch Mac): Datei → Import KNIME Workflow |
| [`daten/bank-full-with-year-aufbereitet.xlsx`](daten/bank-full-with-year-aufbereitet.xlsx) | aufbereitete Projektdaten (mit rekonstruiertem Jahr und Vorgangs-ID) |
| [`dokumentation/Dokumentation-IHK-Projekt.pdf`](dokumentation/Dokumentation-IHK-Projekt.pdf) | Projektdokumentation, 30 Seiten |
| [`praesentation/Abschlusspraesentation-Bank-Marketing.pptx`](praesentation/Abschlusspraesentation-Bank-Marketing.pptx) | Abschlusspräsentation |

Power BI und KNIME erwarten die Excel-Datei unter `C:\IHK_Abschlussprojekt\Daten\`. Im KNIME-Workflow liegt eine Kopie bereits bei: im Knoten *Excel Reader* den Pfad auf „Relative to → Current workflow data area“ und `bank-full-with-year-aufbereitet.xlsx` umstellen. Zum Aktualisieren in Power Query unter *Datenquelleneinstellungen* auf `daten/` umstellen; ohne Aktualisierung zeigt die `.pbix` die importierten Daten.

## Datenquelle und Lizenz

Moro, S., Rita, P. & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306 – Lizenz [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Die Datei in `daten/` ist eine aufbereitete Fassung von `bank-full.csv` (ergänzt um Vorgangs-ID sowie rekonstruiertes Jahr und Datum) und steht ebenfalls unter CC BY 4.0. Bericht, Workflow, Präsentation und Dokumentation sind Arbeiten des Projektteams; alle Mitglieder haben der Veröffentlichung zugestimmt.
