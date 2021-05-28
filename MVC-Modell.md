## Model - View - Controller

### Vorteil
Entkopplung der Programmbestandteile (bzw. "loose coupling", also nur lose Kopplung), verbesserte Wartbarkeit, das Zusammenarbeiten ist deutlich vereinfacht.

### Model
Das Model eines Objektes dient der Datenverwaltung. Es beinhaltet Properties (Eigenschaften), auf die mit gettern zugegriffen oder die durch setter geändert werden können. Es ist also gewissermaßen das Speicherabbild eines Objektes. Das Model kann auch eine Datenbank oder andere persistente Speicherlösung sein, oder auf einem Server liegen. Natürlich gibt es in einem Projekt nicht nur ein Model. :-) Models sind "dumm", beinhalten also selbst keine Logik zur Manipulation der Daten, außer evtl. einfache Abfragen um sicherzustellen, dass kein Nullobjekt zurückgegeben wird. 

### View
Die Oberfläche ist das sichtbare Abbild des Models, also die grafische Oberfläche mit interaktiven und statischen Elementen. Ebenso wie das Model beinhaltet sie keine Businesslogik und manipuliert die Daten im Model nicht direkt. Die interaktiven Elemente der View sind über die Registrierung von Events mit dem Controller verbunden, eine weitere Möglichkeit ist das Databinding.

### Controller
Das Herzstück, welches Model und View verbindet. Hier ist die Businesslogik enthalten um Daten des Models und den Output der View auszulesen, zu manipulieren und die neuen Werte auszugeben. Der Controller kann anders als die View und das Model mit weiteren logischen Programmteilen verknüpft sein.

### Beispiel
In diesem kleinen [Beispielprojekt](https://github.com/HansenBerlin/OOP-JavaFX-Exercises/tree/master/JavaFXEventListener/src) seht ihr zwei Models, einen Controller und die View (fxml in ressources).

### vereinfachtes Schaubild
![](https://raw.githubusercontent.com/HansenBerlin/altenheim-kalender/master/wikiUploads/images/Screenshot%202021-05-28%20161616.png)