## Frontend

Entscheidung für React als Frontend-Framework
### Context and Problem Statement

Im Rahmen eines Uni-Projekts wird eine Webseite entwickelt, die es Nutzern ermöglicht, Dateien hochzuladen, zu optimieren und die optimierten Dateien herunterzuladen. Die Webseite muss ein Admin-Dashboard enthalten, um Presets auszuwählen, Links zu generieren und die Dateioptimierung zu verwalten. Zudem muss die Seite interaktive Funktionen wie Drag-and-Drop und die Anzeige von Statusmeldungen bieten. Es muss ein Framework ausgewählt werden, das für diese interaktive Benutzeroberfläche geeignet ist.

### Decision Drivers

* Die Benutzeroberfläche sollte intuitiv und einfach zu bedienen sein, um ein gutes Nutzererlebnis zu gewährleisten.
* Funktionen wie Drag-and-Drop erfordern eine schnelle und effiziente Verwaltung des UI-Zustands.
* Es sollte einfach sein, das System in Zukunft mit weiteren Features zu erweitern.
* Ein gutes Ökosystem und eine starke Community helfen bei der Lösung von Problemen und der schnellen Umsetzung von Ideen.

### Considered Options

* **React** – Ein populäres JavaScript-Framework, das auf Komponenten basiert und eine gute Unterstützung für die Entwicklung interaktiver und zustandsgesteuerter UIs bietet.

* **Vue.js** – Ein progressives Framework, das eine einfache Lernkurve hat, aber nicht so viele Tools und Bibliotheken wie React bietet.

* **Angular** – Ein vollständiges Framework von Google, das viele Funktionen mitbringt, aber eine steilere Lernkurve hat und für ein kleines Projekt überdimensioniert wirken könnte.

### Decision Outcome

**Chosen option:** React, da es perfekt zu den Anforderungen des Projekts passt. React ermöglicht eine schnelle Entwicklung mit einem komponentenbasierten Ansatz und ist besonders gut für interaktive Webanwendungen geeignet. Für das geplante CMS-Projekt, das eine dynamische Benutzeroberfläche mit Drag-and-Drop, Statusanzeigen und Dateioptimierungsfunktionen benötigt, ist React aufgrund seiner Flexibilität eine gute Wahl.

* Gut, weil React es ermöglicht, wiederverwendbare Komponenten zu erstellen, was die Wartbarkeit und Erweiterbarkeit des Projekts fördert.
* Gut, weil die React-Community viele Lösungen und Bibliotheken bietet, die die Entwicklung beschleunigen (z.B. React-Dropzone für Drag-and-Drop).
* Gut, weil Reacts Virtual DOM eine gute Performance bei der Aktualisierung der Benutzeroberfläche ermöglicht.
* Schlecht, weil React eine zusätzliche Build- und Konfigurationsphase (z.B. mit Webpack und Babel) erfordert, was für kleinere Projekte eine gewisse Komplexität hinzufügt.
* Schlecht, weil die Lernkurve für Anfänger im Vergleich zu anderen Frameworks wie Vue.js etwas steiler sein kann.
### Confirmation
Wie stellen wir sicher, dass die Entscheidung, React zu verwenden, auch wirklich umgesetzt wird?

* Code-Überprüfung: Der Code wird regelmäßig im Team überprüft, um sicherzustellen, dass wir die React-Standards einhalten und der Code gut strukturiert bleibt.

* Benutzeroberflächen-Test: Die Benutzeroberfläche wird getestet, um sicherzustellen, dass sie einfach zu bedienen ist und alles funktioniert.

* Überprüfung der Anforderungen: Wir vergleichen die Entscheidung mit den ursprünglichen Anforderungen des Projekts, um sicherzustellen, dass sie zu den Zielen passt.

### Pros and Cons of the Options
**React**

**Pro**

* Weit verbreitet und gut dokumentiert
* Komponentenbasiert und Skalierbarkeit: React teilt die Anwendung in kleine, wiederverwendbare Komponenten, was den Code sauber und wartbar hält.
* Interaktive Benutzeroberflächen: React bietet eine einfache Möglichkeit, komplexe und interaktive UI-Elemente zu erstellen

**Contra**

* Komplexität für kleinere Projekte: Wenn das Projekt klein bleibt, könnte React unnötig komplex sein und mehr Aufwand verursachen als nötig.
* Erfordert zusätzliche Tools: Für eine vollständige Entwicklung benötigen wir zusätzliche Tools wie Webpack und Babel, was den initialen Aufwand erhöht.

**Vue.js**

**Pro**

* Einfachere Integration und Setup: Vue.js lässt sich schnell in bestehende Projekte integrieren und ist besonders gut für kleinere bis mittelgroße Anwendungen geeignet
* weniger umfassend als React

**Contra**

* weniger verbreitet
* schwieriger zu skalieren



## Backend

### Context and Problem Statement
Im Rahmen eines Projekts wird eine Webanwendung entwickelt, die Nutzern ermöglicht, Dateien hochzuladen, zu optimieren und herunterzuladen. Das Backend muss sicher, leistungsfähig und skalierbar sein, um mehrere gleichzeitige Zugriffe sowie die Verarbeitung großer Dateien zu unterstützen. Zusätzlich werden Funktionen wie Benachrichtigungen und die Verwaltung eines Guthabensystems benötigt. Es muss ein Framework gewählt werden, das die Entwicklung dieser komplexen Backend-Funktionen erleichtert und zukunftssicher ist.

### Decision Drivers

* Das Framework sollte zuverlässig und stabil sein, um umfangreiche Datenverarbeitungsprozesse zu bewältigen.
* Es sollte sicher sein, insbesondere bei der Datenverarbeitung.
* Skalierbarkeit ist entscheidend, um wachsende Anforderungen und gleichzeitige Benutzerzugriffe zu unterstützen.
* Die Integration von Datenbanken und APIs sollte einfach sein.

### Considered Options

* **Spring Boot** – Ein Framework für Java, das schnelle Entwicklung und Integration durch Konventionen über Konfiguration ermöglicht.
* **Django** – Ein Python-Framework, das eine schnelle Entwicklung und integrierten Sicherheitsmechanismen bietet.
* **Node.js mit Express** – Ein leichtgewichtiges, asynchrones Framework für JavaScript, das sich gut für flexible Anwendungen eignet.

### Decision Outcome

**Chosen option:** Java mit Spring Boot, da es die Anforderungen des Projekts in Bezug auf Stabilität und Skalierbarkeit optimal erfüllt. Es bietet eine starke Grundlage für die Verarbeitung großer Datenmengen und gleichzeitiger Benutzerzugriffe. Mit der Integration von APIs und Datenbankunterstützung ist Spring Boot ideal für dieses Projekt geeignet.

**Gut, weil:**
* Leistungsstark und stabil: Spring Boot ermöglicht eine effiziente, stabile Backend-Entwicklung.
* Skalierbarkeit: Spring Boot ist geeignet für Anwendungen, die wachsen oder mehrere Instanzen ausführen müssen.
* Große Community und Ökosystem: Viele Bibliotheken, Plugins und Support-Optionen sind verfügbar.
* Modularität: APIs, Services und andere Funktionalitäten können leicht integriert werden.

**Schlecht, weil:**
* Steilere Lernkurve: Die Einstiegshürde in Spring Boot ist höher im Vergleich zu anderen Frameworks.
Größerer Ressourcenverbrauch: Java-Anwendungen sind tendenziell speicherintensiver als Frameworks wie Node.js.
Overhead für kleinere Projekte: Spring Boot könnte überdimensioniert sein, wenn nur wenige Funktionen benötigt werden.

### Confirmation
Wie stellen wir sicher, dass die Entscheidung für Spring Boot erfolgreich umgesetzt wird?

* Regelmäßige Code-Reviews: Der Code wird regelmäßig überprüft.
* Testing: Unit- und Integrationstests sichern die korrekte Implementierung von Funktionen.
* Performance-Tests: Die Leistungsfähigkeit wird unter Last geprüft.
* Vergleich mit Anforderungen: Das System wird regelmäßig mit den ursprünglichen Projektzielen abgeglichen.

### Pros and Cons of the Options
**Spring Boot**

**Pro**

* Leistungsstark, sicher, skalierbar
* Große Community und Dokumentation
* Modularität

**Contra**

* Steilere Lernkurve
* Ressourcenintensiv

**Django**

**Pro**

* Schnelle Entwicklung dank Python
* Eingebaute Sicherheitsfunktionen

**Contra**

* Performance-Limitierungen bei größeren Anwendungen

**Node.js mit Express**

**Pro**

* Leichtgewichtig und flexibel
* Gut für Echtzeitanwendungen

**Contra**

* Schwächer bei speicherintensiven Prozessen
* Asynchronität kann komplex sein

## Datenbank

Entscheidung für MySQL als Datenbank
### Context and Problem Statement
Für die Entwicklung einer Webanwendung, welche Datei-Uploads, Optimierungen und Benachrichtigungen verwaltet, wird eine Datenbank benötigt, die zuverlässig und effizient Daten speichern und abrufen kann. Die Datenbank muss benutzer- und dateibezogene Informationen, einschließlich Komprimierungsstatus, Guthabenverwaltung und Zugriffsdaten sicher speichern. Sie sollte skalierbar sein, um wachsende Anforderungen zu bewältigen, und leicht mit dem Backend integriert werden können.

### Decision Drivers
* Zuverlässigkeit und Stabilität: Die Datenbank muss stabil und ausfallsicher sein, um Datenverluste zu vermeiden.
* Skalierbarkeit: Die Datenbank sollte in der Lage sein, mit zunehmender Datenmenge und Benutzeranzahl mitzuwachsen.
* Kompatibilität: Die Datenbank sollte sich problemlos mit dem gewählten Backend-Framework (Spring Boot) integrieren lassen.
* Performance: Die Datenbank muss schnelle Lese- und Schreiboperationen für datenintensive Anwendungen bieten.

### Considered Options
* MySQL – Eine relationale Open-Source-Datenbank, die weit verbreitet und gut dokumentiert ist.
* PostgreSQL – Eine fortschrittliche relationale Datenbank, bekannt für ihre umfangreichen Funktionen und ACID-Konformität.
* MongoDB – Eine NoSQL-Datenbank, die flexibel ist und für unstrukturierte Daten verwendet werden kann.

### Decision Outcome
**Chosen option:** MySQL, da es die beste Balance zwischen Leistung, Zuverlässigkeit und Einfachheit bietet. MySQL ist ein bewährter Standard für relationale Datenbanken und lässt sich nahtlos mit Spring Boot integrieren. Es eignet sich ideal für strukturierte Daten und unterstützt alle wesentlichen Anforderungen des Projekts, einschließlich Benutzerdatenverwaltung, Statusverfolgung und Transaktionssicherheit.

**Gut, weil:**
* Einfach und zuverlässig: MySQL ist leicht zu konfigurieren und bietet eine stabile Grundlage für relationale Daten.
* Optimiert für Webanwendungen: MySQL ist bekannt für seine Leistung in datenintensiven Anwendungen.
* Skalierbarkeit: Unterstützt vertikale und horizontale Skalierung, wenn die Anforderungen steigen.

**Schlecht, weil:**
* Begrenzte fortgeschrittene Funktionen: Im Vergleich zu Anderen fehlen einige erweiterte Funktionen, wie z. B. komplexere Abfragen
* Performance bei extrem großen Datenmengen: Kann bei sehr großen Datensätzen und extremen Workloads an Grenzen stoßen.
* Schwächer bei NoSQL-ähnlichen Anforderungen: Für nicht-relationale oder flexible Datenstrukturen wäre MongoDB besser geeignet.

### Confirmation
Wie stellen wir sicher, dass die Entscheidung für MySQL erfolgreich umgesetzt wird?

* Integrationstests: Die Datenbankintegration wird mit Spring Boot getestet, um sicherzustellen, dass alle Abfragen und Transaktionen korrekt funktionieren.
* Lasttests: Die Datenbank wird unter verschiedenen Bedingungen getestet, um ihre Performance zu überprüfen.
* Vergleich mit Anforderungen: Die Datenbank wird regelmäßig mit den ursprünglichen Anforderungen abgeglichen.

### Pros and Cons of the Options
**MySQL**

**Pro**

* Einfach zu verwenden
* Starke Community und Dokumentation
* Optimiert für Webanwendungen

**Contra**

* Begrenzte erweiterte Funktionen
* Performance bei extrem großen Datenmengen begrenzt

**PostgreSQL**

**Pro**

* Mächtige Funktionen und Erweiterbarkeit
* Sehr robust

**Contra**

* Steilere Lernkurve
* Komplexität für einfache Projekte könnte unnötig sein

**MongoDB**

**Pro**

* Flexibilität für unstrukturierte Daten
* Hohe Skalierbarkeit

**Contra**

* Nicht geeignet für stark relationale Daten
* Erfordert oft eine neue Denkweise