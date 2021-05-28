## Projektorganisation

### Weeklys
* Wir treffen uns Freitags um 10 um die Fortschritte zu besprechen und Aufgaben zu verteilen
* Die Frequenz sollte erhöht werden wenn es Richtung Mitte Juni geht

### Tickets
* Die Issues sollten lieber kleinteilig und konkret, als zu allgemein, beschrieben werden
* Jedes Issue hat eine klare Definition of Done: also: welche Kriterien müssen erfüllt sein, damit es abgeschlossen werden kann? Kann bei einfachen Tickets auch aus dem Text der Aufgabe hervorgehen (Erstellung von UnitTests für Klasse XY - DOD: Test fertig und funktional, klar...)
* Jedes Issue hat mindestens ein PRIO, ein WORKLOAD, ein PROZESS und ein Tickettyp- Tag.
* Ein Issue muss dem Projekt Altenheim zugewiesen werden
* wenn mögloch sollte ein Issue einem Meilenstein zugewiesen werden
* wer welche Tickets übernimmt können wir im Team besprechen

### Kanban
* Die Tickets können manuell in den nächsten Block gezogen werden, bei codebezogenen Tickets ändert sich der Status automatisch (s.u.). 
* Jedem Ticket ist eine Person zugewiesen, bevor es als DONE deklariert wird, sollte diese Person es auf INREVIEW setzen und einen Reviewer zuweisen. Erst dann kann es vom Reviewer auf DONE gestellt werden.
* Andere können wie üblich mit @username verlinkt werden, Tickets werden mit #Ticketnummer direkt verlinkt

### SCM
Wirkt erstmal teilweise kontraintuitiv, ist aber ein Traum wenn man es mal kennengelernt hat - auch für kleine und private Projekte. Der Flow ist grundsätzlich so:
* Ein Bug- oder Improvementticket wird erstellt
* wenn mit der Bearbeitung begonnen wird, wird ein Branch aus Development mit der Ticketnummer gezogen
* das remoterepo wird lokal synchronisiert (ggfs clone beim ersten mal)
* der erstellte Branch wird ausgechekt und bearbeitet
* commits können erstmal nur lokal erstellt werden oder direkt gepusht werden - allerdings NUR in den aktuellen Branch
* Wenn das Ticket fertig bearbeitet ist, wenn ein Pull Request (PR) erstellt mit dem Ziel development. Dem PR wird ein Reviewer zugewiesen.
* Wenn der Reviewer den PR freigibt, wird der Branch in development gemergt.
* Wichtig: es sollen immer nur die Tasks des einen Tickets in dem Branch bearbeitet werden um Versionskonflikte zu vermeiden.
* also: Branch ziehen, checkout, bearbeiten, commit, push, PR, Review, merge