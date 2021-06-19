## Ergebnisse der Weeklys / Biweeklys
Hier können wir kurz die Fortschritte der Weeklys / Biweeklys mit Verlinkung der Tickets dokumentieren.


* [30. April](#30-april) 
* [7. Mai](#7-mai)
* [14. Mai](#14-mai) 
* [21. Mai](#21-mai)
* [28. Mai](#21-mai) 
* [1. Juni](#1-juni) 
* [4. Juni](#4-juni) 
* [8. Juni](#8-juni) 
* [11. Juni](#11-juni) 
* [18. Juni](#18-juni) 

### 30. April:
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| Ideen entwickeln  | [#11](../issues/11)  | Programmierhilfe, BWL-Planspiel, Newsscraper, HWR-Kalender-Scraper, Lottovorhersage, Dateiverwaltung, Arbeitszeitverwaltung |
| Entscheidung für eine Idee  | [#12](../issues/12)  | Wir wollen eine App entwickeln um die Terminsuche und -verwaltung zu vereinfachen und den HWR Stundenplan einzubinden. |
| grobe Rollenverteilung | |  Alle im Team wollen aktiv programmieren, Hannes und Nico stehen bei Sackgassen für Fragen zur Verfügung. Die Rollen sollen später noch etwas konkretisiert werden (UI, Businesslogik, ggfs. Schreiben von Tests). |

### 7. Mai
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| Erstellen von Userstories | [#21](../issues/21) | Jeder hat drei Userstories erstellt. [#22](../issues/22) [#23](../issues/23) [#24](../issues/24) [#25](../issues/25) [#26](../issues/26) [#27](../issues/27) [#28](../issues/28) [#29](../issues/29) [#30](../issues/30) [#31](../issues/31) [#32](../issues/32) [#33](../issues/33) [#34](../issues/34) [#35](../issues/35) [36](../issues/36) [#37](../issues/37) [#38](../issues/38) [#39](../issues/39) [#115](../issues/115) [#116](../issues/116) [#117](../issues/117) |
| Spezifizierung der Idee | | Wir wollen die App für Desktop (nicht mobile) umsetzen. Wir wollen in einem POC probieren, ob wie APIs einbinden können um Wegstrecken und Öffnungszeiten mit einzubeziehen. Kurzpräsentation soll erstellt werden für OOP-Kurs. |
| Einigung Projektmanagementsystem | | Wir wollen GitHub als PM System und für die Sourcecodeverwaltung nutzen. |
| grobe Definition der Meilensteine | | Wir wollen das Projekt möglichst nicht in die Praxisphase strecken, da einige von uns dann sehr wenig Zeit haben werden. |

### 14. Mai
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| Commitment weiteres Vorgehen |  | Wir erstellen/verfeinern die Meilensteine [Milestones](https://github.com/HansenBerlin/altenheim-kalender/milestones) |
| Protoyp? | [#56](../issues/56) [#69](../issues/69) [#66](../issues/66) [#59](../issues/59) [#58](../issues/58) [#47](../issues/47) [#44](../issues/44) [#43](../issues/43) [#42](../issues/42) | Wir wollen einen Prototypen erstellen um den Aufwand für die Ideen einer API-Anbindung für Wegdauern und Öffnungszeiten zu ermitteln. Auch die Logik zur Terminsuche mit gemockten Terminen (Arrays) soll ausprobiert werden, ebenso wie der Aufruf des im OS verlinkten Mailclients. Eine Klasse zur zufälligen Generierung der gemockten Termine soll das Testen mit dynamischen Terminen ermöglichen. |
| Researches | [#40](../issues/40) [#41](../issues/41) [#60](../issues/60) | Vor Erstellung des Prototyps sollen kurze Researches erfolgen: Welche Kalenderframeworks gibt es und erfüllen diese unsere Anforderungen? Welche APIs gibt es und erfüllen diese unsere Anforderungen? Anforderungen je funktional und ressourcenorientiert (kostenlos). |
| Lastenheft | [#14](../issues/14) [#15](../issues/15) | Zunächst soll definiert werden, welche Gliederung das Lastenheft haben soll, da wir ein "vollständiges" Lastenheft für einen Overkill halten. |
| UI Mock | [#73](../issues/73) | Eine grober Entwurf für die Nutzeroberfläche soll erstellt werden (Adobe XD, Stift und Papier) |
| Aufgabenverteilung für die Woche |  | s. Tickets |
| Entscheidung UI Framework | | Wir entscheiden uns für JavaFX um zusätzlichen Aufwand durch JS Frameworks zu vermeiden, den wir im Rahmen dieses Projektes nicht für angemessen halten. |
| Präsentation | | Wir haben eine [Kurzübersicht](https://raw.githubusercontent.com/HansenBerlin/altenheim-kalender/master/wikiUploads/images/Kalenderapp.png) erstellt, die von Corentin im Kurs vorgestellt wird. |

### 21. Mai
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| Protoyp Ergebnis |  | Ein Protyp mit POCs der API-Idee und smarten Suche wird vorgestellt. Die APIs können von Google genutzt werden und sind bis zu einer Requestzahl, die in diesem Rahmen völlig ausreicht, einfach nutzbar. Eine Factoryklasse erzeugt zufällige Termine für ein Kalenderjahr, die durch die smarte Vorschlagslogik für neue Terminvorschläge ausgeschlossen werden. Die Berechnung zusätzlicher Wegstrecken anhand der Ergebnisse die der JSON Request liefert, funktionieren. |
| Architektur informelles Ergebnis |  | Der Prototyp wurde auf Basis des MVC Models erstellt, so dass wie das Gerüst später als Basis nutzen können und nicht komplett von vorne anfangen wollen. Um Tests zu ermöglichen wurden Dependency Injections (ohne Framework, Konstruktorinjektion) implementiert. |
| Kalenderframework Ergebnis | | CalendarFX, welches inzwischen OpenSource zur Verfügung gestellt wird und alle Basisfunktionen bietet, die wir für die Grundkalenderfunktionen benötigen, wird als Framework ausgewählt. [#40](../issues/40) |
| UI Mock Zwischenstand | [#73](../issues/73) | Der Entwurf wird vorgestellt und soll weiterentwickelt werden (Scene Builder zur Erstellung der .fxml files) |
| Lastenheft Zwischenstand | [#14](../issues/14) [#15](../issues/15) | Vorstellung der geplanten Struktur/Gleiderung. Zunächst soll ein Lastenheft erstellt werden in dem alle Anforderungen definiert werden. Dieses soll "simuliert" in der nächsten Woche von der Gegenseite (Firma) auf Machbarkeit geprüft werden und entsprechend ein Pflichtenheft daraus erstellt werden |
| Research CI & CD | [#93](../issues/93) [#52](../issues/52) | optional, aber Hannes guckt mal wie Testautomatisierung und Deployment der Pakete in GitHub integrierbar sind, u.a. um Probleme durch unterschiedliche Bibliotheken und REs zu vermeiden (Maven oder Gradle?) |
| Aufgabenverteilung für die Woche |  | s. Tickets |


### 28. Mai
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| Ergebnisse UI Mock | | Robert und Nico R. stellen den Entwurf der GUI vor. Feedback bis nächsten Dienstag im Ticket, dann Verfeinerung [#73](../issues/73)|
| Ergebnisse Lastenheft | | Kamilla und Corentin stellen das Lastenheft vor, die bisherigen "Entwickler (Firma)" des Prototyps stellen Fragen zu Unklarheiten. Größtenteils ist aber allen die Anforderung klar. Das LH soll noch etwas überarbeitet werden und dann als Grundlage fürs PH dienen. |
| Ergebnisse CI/CD | | Mit Maven als Grundlage wurde eine CI (Unittests, statische Codeanalyse, Code Vulnerability Check, Build) und CD (Deployment eines packages bei erfolgreichem Merge in den master) realisiert. [Actions](https://github.com/HansenBerlin/altenheim-kalender/actions)|
| Erstellung Pflichtenheft | [#114](../issues/114) | s.o., technisch dezidierter. Block: Dozenten fragen, ob wirklich beides notwendig ist. |
| POC Importe | [#103](../issues/103) | Bevor das Feature ins Pflichtenheft übernommen werden kann muss in einem POC die Machbarkeit geprüft werden und eine Ressourceneinschätzung erfolgen. |
| POC Exporte | [#104](../issues/104) | analaog zu 103 |
| POC HWR Scraper | [#102](../issues/102) | analog zu 103 und 104 |
| Umbau der Factory | [#98](../issues/98) | Die Factory zur Erzeugung der Kalendereinträge muss an CalendarFX angepasst werden. |
| Umbau der Vorschlagslogik | [#99](../issues/99) | analog (Anpassung), blocked by: 98 |
| Implementierung des UI Entwurfs | [#94](../issues/94) [#119](../issues/119) | Der Entwurf soll ab Dienstag (Rückmeldeschluss) implementiert werden. Check: Können in einer Stage mehrere FXML Files geladen werden (Entkopplung der Views)? |
| Architektur | [#17](../issues/17) [#18](../issues/18) [#50](../issues/50) | Als Vorbereitung auf die Erstellung der UML Klassendiagramme und um alle auf einen Stand für das geplante Pattern zu bringen, ist ein extra Termin für Dienstag, den 1.6., 21 Uhr angesetzt.  |
| Aufgabenverteilung | | s. Tickets, das meiste soll in der nächsten Woche in 2er Teams (PP) umgesetzt werden |


### 1. Juni
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| Kurzes Update der Fortschritte |  | alles klar soweit |
| Erstellung Architekturmodell | | erledigt: [#17](../issues/17) und [#50](../issues/50) kurze Einordnung MVC und Commitment auf Modell, gemeinsame Erstellung am Whiteboard. Ergebnisse: 1. [Whiteboard](https://raw.githubusercontent.com/HansenBerlin/altenheim-kalender/master/wikiUploads/images/MicrosoftTeams-image.png) 2. [grafisch](https://raw.githubusercontent.com/HansenBerlin/altenheim-kalender/master/wikiUploads/images/Architektur%20Planner%20High%20Level%20(4).png) |


### 4. Juni
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| "Abnahme" Lastenheft | | Bis auf kleinste Änderungen alles super, also [#15](../issues/15) abgeschlossen. |
| Update (jeweils ca. 5 Minuten) der Zwischenergebnisse der 2er Teams | | s.u. |
| POCs Import und Export | [#103](../issues/103) [#104](../issues/104) | verschiedene Bibliotheken ausprobiert, Import vorhandener ICS Files mit diesen nicht reibungslos. Kalenderobjekte von CalendarFX sind mit denen der libs nicht kompatibel. Idee ist es einen Wrapper zu bauen, der Start und Enddatum, sowie Zeiten und Terminname für das jeweils andere Objekt "übersetzt". Evtl. Zwischenergebnis im Biweekly am Dienstag. |
| Scraper und Parser | [#102](../issues/102) | Sehr herausfordernd aufgrund der chaotischen HTML des HWR Kalenders, sollte aber mit eigenem Parser gehen (keine lib), funktionsfähiges Zwischenergebnis ist für Dienstag angestrebt. |
| Umbau der Factory | | Ist umgebaut und kann jetzt fürs Testen der Smarten Suche genutzt werden. [#98](../issues/98) |
| Umbau der Vorschlagslogik | [#99](../issues/99) | heute kein Ergebnis, funktionierender Zwischenstand Dienstag? |
| Implementierung des UI Entwurfs | | [Ergebnis](https://raw.githubusercontent.com/HansenBerlin/altenheim-kalender/master/wikiUploads/images/grundlayout.gif) des UI Prototyps wird besprochen, [Farbpattern](https://raw.githubusercontent.com/HansenBerlin/altenheim-kalender/master/wikiUploads/images/colorpattern.png) finden alle gut, Anmerkungen zur SmartView in [#125](../issues/125) Robert passt den Kalender entsprechend der festgelegten Farben in den CSS Files an. Als UI Framework wollen wir gerne JMetro benutzen, welches sich stilistisch an Win10 orientiert und alle notwendigen Elemente unterstützt und durch CSS Files einfach an unsere Farbpalette anpassbar ist. |
| FR | [#115](../issues/115) [#117](../issues/117) | Featurerequests für Spracheinstellung (E/DE) wird angenommen, FR für zusätzliche Statistiken angenommen aber als lowest prio eingestuft |
| neue Tasks bis Dienstag | [#134](../issues/134) [#140](../issues/140) | alle arbeiten an den o.g. weiter, plus Refactoring der MainView Klasse und Anpassung der Klassenstruktur, so dass dann alle Funktionen einfach eingebaut werden können. |
| Nächster Termin | | Dienstag 12.30 |


### 8. Juni
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| POCs Import und Export | [#103](../issues/103) [#104](../issues/104) | Biweekly Lib erschwert die Umwandlung, wel deprecated Java Klassen verwendet werden. Nochmal Research nach anderen, aktuelleren libs. |
| Scraper und Parser | [#102](../issues/102) | Durch Row und Columnspan Definitionen in der HTMl extrem fehleranfällig. Plan B: Download der ICS von der Webseite und Import über o.g. Funktionalität. Es bleibt also das regelmäßige Scraping der Website, Idee durch Nutzereingabe auch andere Fachbereiche/Kurse zu definieren - Scraper müsste entsprechend auf Robusheit getestet werden. |
| Implementierung des UI Entwurfs | | CSS Files für beide Modi fertig, noch kleine Anpassungen, kann aber als abgeschlossen angesehen werden. |
| Anpassung der Klassenstruktur und Refactoring | | erledigt: [#134](../issues/134) [#140](../issues/140) ermöglichen eine einfache modulare Integration der anderen Controller |
| Vorschlagslogik | [#99](../issues/99) [#152](../issues/152) | Grundmethode zur Suche freier Slots läuft, Testcases sollen mit Unittests abgedeckt werden, jetzt Erstellung weiterer Methoden für die Suche (Datenaufbereitung und konkrete Vorschläge) |
| Research Persistenz | [#158](../issues/158) | Zum Speichern der (evtl. recht großen) Kalendereintragssammlungen sollten wir mal die Serialisierung von Java auf Performance checken und je nach Ergebniss ggfs. über Objekt vs. relationale DB nachdenken. |
| Aufgaben | | Weiterarbeit an Tickets für Import, Export, Scraping, UI, Vorschlagslogik bis Freitag |
| nächster Termin | | Freitag, 11.6 |


### 11. Juni
| Thema | Tickets | Ergebnis |
| --- | --- | --- |
| POCs Import und Export | [#103](../issues/103) [#104](../issues/104) | Neue lib (ical4) ausprobiert, funktioniert gut auch für unsere Kalenderobjekte. POCs done, jetzt Implementierung |
| Scraper und Parser | [#102](../issues/102) | Kann die nun zuverlässige Import Funktion nutzen, also muss nur noch der Scraper gebaut werden, Estimation: funktional bis zur Retro |
| Vorschlagslogik | [#99](../issues/99) [#152](../issues/152) | Tests für alle Cases bestätigen die Funktionalität der nochmal refactorten Methode. Nächster Schritt eine Methode zur Datenaufbereitung des Userinputs und eine nachgelagerte Methode um konkrete Vorschläg in den ermittelten Slots zu machen. |
| Persistenz |  | [#158](../issues/158) done. Java Serialisierung für unsere Usecases ausreichend in der Performance (ca. 2 sec für ser/deser. für 10k komplexere Kontakteinträge), funktioniert aber aufgrund privater Properties der verwendeten Klassen des Kalenderframeworks für die Einträge nicht zuverlässig. Datenbanken nach Besprechung als Overkill eingeordnet. Nutzung der Parsingfunktionen des Frameworks für Import Export kann für Persisietierung verwendet werden, Benchmark ca. 500ms für 500k Einträge load/save. Settings etc. werden analog der Kontakte serialisiert (noch keine Implementierung) |
| Architektur |  | [#158](../issues/158) done. Bau der Objekte nach DI Konzept in einer Objectfactory, ist implementiert, [PR heute abend](https://github.com/HansenBerlin/altenheim-kalender/pull/164/files) an alle mit Kommentaren für ein besseres Verständnis |
| Sprint Planning | [LABEL CURRENT SPRINT](../../issues?q=label%3A"CURRENT+SPRINT") | Kurzes Commitment der Planung: Sprintziel setzen, Input aus Backlog und teilweise Tickets die schon bearbeitet werden, Refinement der Inputtickets, Zuordnung der Personen; Erstellung eines Labels zum Taggen der Tickets für den Sprint |
| Ziel |  | Einbau in die vorhandene Architektur der bereits erstellten bzw. während des Sprints fertig gestellten Kernfunktionalitäten "Smarte Suche", "Import", "Export", "HWR Kalender Scraping", "Persistierung der Kalendereinträge (Speichern und Laden beim Starten). Zur Retro wollen wir eine lauffähige Version, die über die bereits erstellte UI diese Funktionalitäten bereitstellt und aufruft, sowie einen validen Output liefert. |
| Vorbereitung Vortrag OOP Kurs |  | Themen: Analyse (Usecasediagramm), Konzept (Klassendiagramm eines Usecases), Überbau (Architektur, Design Pattern). Je 2er Teams, die 10 Minuten vorbereiten mit Grundlage des SmartSearch Usecases: Analyse: Kamilla, Robert; Konzept: Nico S. und Corentin; Überbau: Danny und Hannes, Nico R. ordnet sich noch zu |
| nächster Termin |  | Dienstag 9 Uhr mit Anna Saucken, anschließend Zwischenstand/Biweekly |

### 18. Juni
| Thema | Tickets | Ergebnis |
| Sprintziel |  | größtenteils erreicht, die Hauptfunktionen können über Dummybuttons angesteuert werdnen und funktionieren. Die Einbeziehung der Wege und Öffnungszeiten in der smarten Suche klappt noch nicht und wurde für die Präsentation hardgecoded. |
| Aufgaben für die nächste Woche |  | Aufgrund der Klausur wollen wir etwas kürzer treten. Alle überprüfen die Userstories an denen sie im Sprint gearbeitet haben, aktualisieren die Tasks und erledigen ggfs. noch fehlende Subtasks dieser Stories die es nicht in das Sprintziel geschafft haben. Wir sollen aber keine neuen Tickets zuweisen, aber auf jeden Fall Tickets erstellen wenn noch Tasks auftauchen oder Fehler entdeckt werden. |


