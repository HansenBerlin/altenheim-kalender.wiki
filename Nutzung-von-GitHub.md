## Begriffe
* **clone**: initiales kopieren von einem remote in einen lokalen workspace (geht auch ohne Account)
* **fetch**: aktualisieren eines local repos von remote
* **checkout**: Branch wechseln
* **staging**: „sammeln“ von geänderten Dateien die commitet werden sollen
* **commit**: „(zwischen)speichern“ der Änderungen (nicht Dateien) im local branch
* **push**: aktualisieren des remotebranchs (commitmessages und Dateien)
* **pull**: aktualisieren eines lokalen branches 
* **merge**: verschmelzen von zwei Branches
* **checkin**: Code „liefern“
* **pull request (PR)**: “Antrag” den aktuelleren branchs in einen zurückliegenden (i.d.R.   parent) zu pullen mit dem Ziel zu mergen. Hoffentlich in Verbindung mit einem:
* **code review**: Feedback zum Code durch andere Entwickler durch Inlinekommentare und   Freigabe (approve) oder Zurückweisung (reject oder decline) des PR’s. 
* **codefreeze**: keine weiteren merges in den Produktivbranch vor Releases
* **fork**: Abspaltung eines gitrepos und dadurch Eröffnung eines neuen repos auf Grundlage   des alten zur Weiterentwicklung
* **blame**: Aufschlüsselung der Änderungen nach Autor_in pro Datei
* **commit message**: kurze Info über Änderungen, folgt oft Vorgaben (vorangestellt: Add, Fix,   Refactor... plus message) und/oder beinhaltet die Ticketnummer
* **build (#)**: kompilierte Binärdatei des Sourcecodes, mit jeder (erfolgreichen)   Kompilierung (build) wird die Buildnummer inkrementiert
* **versioning**: != Buildnummer, für Releaseversionen nach unterschiedlichen Schemata (z.B.   major.minor.build  0.12.42)

## Do's
* sinnvolle Referenzierungen (PRs, Tickets, Issues, Branches) #Ticket @Contributor *[]Todo
* Erzeugung eines eigenen Branches pro Issue/Vorhaben, PR nach Erledigung 
* nicht an tausend Branches gleichzeitig arbeiten
* kleinteilig arbeiten, bestenfalls nur an einer Klasse
* commits und push nur in den jeweiligen branch
* kurze und aussagekräftige commitmessages (ggfs. mit Prefix und/oder Ticketnummer)
* der eingecheckte Code soll immer besser sein als der ausgecheckte (Boy Scout Rule)
* außer für minifixes (z.B. Typos) PR‘s immer mit Review
* ggfs. den anschließenden merge an Voraussetzungen knüpfen (erfolgreiche Unittests, Linter, statische Codeanalyse)
* klares Feedback in den Reviews, unabhängig des Erfahrungslevels, aber nicht selber Änderungen vornehmen (you code it, you own it). Unbedingt auch Kleinigkeiten ansprechen, was einmal drin ist wird oft lange nicht mehr angefasst.
* Mut zur Überarbeitung auch von fremdem Code
* Lib-Files nur ausnahmsweise, besser Verweise in eigener Datei, z.B. Maven
* immer einen stablebranch garantieren (Master/Main)
* einheitliche Versionierung und Nummerierung   der Builds

## Dont's
* Erweiterung der eigentlichen Aufgabe auf andere Klassen (insb. wenn im Team gearbeitet wird) 
* Ändern von „fremden“ Code außerhalb des Tickets, weil ihr ihn nicht versteht (Blame!)
* Mammut PRs mit der Erwartung eines sofortigen Reviews	
* Passwörter, Zugangsdaten oder Keys im Sourcecode (maximal für POCs in privaten Repos, dann aber später rausnehmen und ändern)
* Push in den Master/direkt auf dem Master arbeiten
* Direkte Bearbeitung von Dateien im Browser, insbesondere nicht in zurückliegenden Branches
* push --force um Mergekonflikte zu umgehen

## Nutzung in der IDE
* eclipse: Rechtsklick auf Projektordner -> Teams und/oder eigenes Fenster; Achtung: Wenn in eclipse das SCM Fenster schon auf ist, müssen die Files vor dem commit gestaged werden.
* VSCode: Branchicon auf linker Seite -> Dreipunktmenü; automatisches Staging aller Files durch Commit, kann aber auch selektiv über einen Klick auf das „+“ neben der Datei erfolgen
* Cool kids use cmd or shell, gängigste Befehle:
  * git fetch --all
  * git init myNewRepository
  * git clone https://www.github.com/user/reponame
  * git stage --all
  * git commit -m “my commit message”
  * git checkout nameOfBranchToCheckout
  * git push
  * git pull


## Gitflow
![](https://github.com/HansenBerlin/altenheim-kalender/blob/master/wikiUploads/images/gitflow%20(2).png)





