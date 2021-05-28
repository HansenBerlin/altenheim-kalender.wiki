## Vorteil
Testbarkeit, weil keine fest gebundenen (tightly coupled) Abhängigkeiten entstehen. Wenn das der Fall ist kann beim Testen nicht sichergestellt werden, dass statt in der getesteten Unit (Methode) der Fehler nicht vielleicht in einem Objekt entsteht, welches von der Unit verwendet wird. DI ermöglicht das Mocken der Abhängigkeiten. Implizit entsteht der Vorteil dadurch beim Schreiben der Tests unerwünschte Abhängigkeiten offenbar werden und im Code behoben werden müssen. _Ihr erkennt das meistens recht schnell wenn eigene Objekte innerhalb einer Methode erzeugt werden (schlecht)._

Der zweite Vorteil ist die lose Kopplung der Komponenten, eine bessere Wartbarkeit und Zusammenarbeit. Zudem ist durch die modulare Struktur der Code an den erwünschten Stellen schnell austauschbar ohne das die Gesamtfunktionalität gefährdet wird.

## Grundlegende Funktion
Abhängigkeiten werden nicht in einer hierarchischen Struktur weitergegeben, sondern beim Aufruf des Programms, z.B. durch Konstruktorinjektion, an die Objekte übergeben, die diese Abhängigkeiten benötigen. Diese müssen also nicht im Programmflow gebaut werden, sondern werden schon vorher erzeugt und nur dort bereitgestellt wo sie benötigt werden. 

Dadurch ist es z.B. möglich auf statische Aufrufe komplett zu verzichten. Werden die Abhängigkeiten, die global manipuliert werden sollen, an Interfaces gebunden, ist eine sichere Kapselung garantiert.

DI basiert auf dem Konzept der Inversion of Control (IOC). High Level Objekte bauen sich nicht die Low Level Objekte, die sie brauchen, sondern bekommen diese übergeben (Prinzip: High Level Objekte dürfen nicht von Low Level Objekten abhängen, beide sollten von Abstraktionen abhängen, also Interfaces oder abstrakten Klassen). 

## Beispiel
Ich habe [hier mal](https://github.com/HansenBerlin/dependencyInjectionDemo) ein schnelles Beispiel zur Veranschaulichung erstellt. DI und IOC werden hier mit Interfaces realisiert.

## Vereinfachtes Schaubild
Ein stark vereinfachtes Beispiel zeigt im Vergleich ganz gut, wie DI konzeptionell funktioniert:

![](https://devopedia.org/images/article/30/4020.1536743448.gif)