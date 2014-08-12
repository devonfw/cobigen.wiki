## CobiGen - Code-based incremental Generator

CobiGen ist eine generische Generatorlösung für den Einsatz in Java-Projekten.
Durch einen Template-basierten Generierungsansatz kann jede textbasierende Form von Output generiert werden, welche zuvor in einem Template spezifiziert war.

**Input:**

* Java-Klasse
* ... weitere Eingabedaten denkbar, aber bisher noch nicht implementiert

**Output:**

* jeder textbasierte Inhalt

**Besonderheiten & Features:**

* Inhalte können nicht nur in neue Dateien generiert werden, sondern auch in bereits bestehende Dateien mittels struktureller Merge-Mechanismen
 * Strukturelle Merge-Mechanismen sind implementiert für Java, XML und Properties-Dateien
 * Konflikte können je nach Konfiguration zur Ersetzung oder zum Bestehenbleiben der existierenden Implementierung führen
* Für CobiGen existiert eine Eclipse-Integration
* CobiGen wird ausgeliefert mit einer ausführlichen Dokumentation
* Wartungsupdates kommen allen den CobiGen nutzenden Projekten zugute

**Einige Beispiele aber lange nicht alle bisherigen Anwendungsgebiete:**

* Generierung eines CRUD Interfaces nach Register Factory Architekturvorgaben aus Hibernate Entitäten (Templates liegen publiziert im SVN)
* Generierung von Typhierarchien und Interface-Methodenimplementierungen von und in Hibernate Entitäten aufgrund von Attributnamen
* Generierung von Hash-/Equals-Methoden und Copy-Konstruktoren abhängig von den Attributen einer Klasse und deren Typhierarchie. Einschließlich Regenerierung bei Änderungen an den Attributen
* Generierung von Builder-Klassen zur Testdatenerzeugung
* Extraktion von Testklassen, deren Methoden und JavaDoc in ein csv Format zum import in Excel


