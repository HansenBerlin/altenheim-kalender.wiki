## Begriff
* CD (Continous Delivery) umfasst CI (Continous Integration)
* Ziel von CI: kontinuierliche Integration aller Codebestandteile eines Projekts (mehrere Entwickler, Sprachen, Frontend, Backend, APIs) durch automatisierte Builds, Tests und Merges
* Ziel von CD: kontinuierliche Bereitstellung eines stabilen Branchs und Auslieferung stabiler Builds auf Deploymentserver
* Vorteile: weniger Overhead in Projekten, geringere Fehlerqoute, hohe Transparenz gegenüber Kunden, bessere Wartbarkeit
* eigentlich geht Agile Entwicklung nicht ohne CI/CD

## Integration in GitHub
Die folgenden Tools bieten ein gutes Gleichgewicht aus Einsteigerfreundlichkeit und Funktion:
* Maven oder Gradle (automatische Paketverwaltung für Javaprojekte und gute Basis um CI in   Github zu nutzen)
* JUnit: ausgereiftes Framework für Unit Tests unter Java
* Mockito: Framework zum Mocken von Objekten für Unittests (fortgeschritten)
* codefactor.io: Service für statische Codeanalyse, einfache Integration in GitHub und für OS   Projekte kostenlos
* GitHub Actions: durch Events (push, PR, neues Issue) getriggerte Skripte (yaml), die   vorkonfigurierte Actions abrufen können und/oder shell-Befehle ausführen
* Docker & Dockerhub: Deployment der Binarys als Dockercontainer (als GitHub Action)
* GitHub Releases (stellt nach eigenem Versionsschema des Sourcecode als Paket bereit) 
* GitHub Pages: automatische Erstellung und Aktualisierung einer Webseite zum Repo
* GitHub Projects: einfache Projektverwaltung nach Kanbanstyle

## Konkrete Umsetzung in unserem Repo
## Deployment
## Versionierung und Buildnummern
## Abhängigkeiten

## Vereinfachtes Schaubild
![](https://raw.githubusercontent.com/HansenBerlin/altenheim-kalender/master/wikiUploads/images/grafik%20CI%20CD.png)

