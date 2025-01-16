<>---
# These are optional metadata elements. Feel free to remove any of them.
status: accepted
date: 04.12.2024
decision-makers: Nicole Neufeld
---

# Entscheidung für React als Frontend-Framework

## Context and Problem Statement

Im Rahmen eines Uni-Projekts wird eine CMS-Webseite entwickelt, die es Nutzern ermöglicht, Dateien hochzuladen, zu optimieren und die optimierten Dateien herunterzuladen. Die Webseite muss ein Admin-Dashboard enthalten, um Presets auszuwählen, Links zu generieren und die Dateioptimierung zu verwalten. Zudem muss die Seite interaktive Funktionen wie Drag-and-Drop und die Anzeige von Statusmeldungen bieten. Es muss ein Framework ausgewählt werden, das für diese interaktive Benutzeroberfläche geeignet ist.

## Decision Drivers

* Die Benutzeroberfläche sollte intuitiv und einfach zu bedienen sein, um ein gutes Nutzererlebnis zu gewährleisten.
* Funktionen wie Drag-and-Drop erfordern eine schnelle und effiziente Verwaltung des UI-Zustands.
* Es sollte einfach sein, das System in Zukunft mit weiteren Features zu erweitern.
* Ein gutes Ökosystem und eine starke Community helfen bei der Lösung von Problemen und der schnellen Umsetzung von Ideen.


## Considered Options

* **React** – Ein populäres JavaScript-Framework, das auf Komponenten basiert und eine gute Unterstützung für die Entwicklung interaktiver und zustandsgesteuerter UIs bietet.
* **Vanilla-Code** - 


## Decision Outcome

Chosen option: **React**, da es perfekt zu den Anforderungen des Projekts passt. React ermöglicht eine schnelle Entwicklung mit einem komponentenbasierten Ansatz und ist besonders gut für interaktive Webanwendungen geeignet. Für das geplante CMS-Projekt, das eine dynamische Benutzeroberfläche mit Drag-and-Drop, Statusanzeigen und Dateioptimierungsfunktionen benötigt, ist React aufgrund seiner Flexibilität eine gute Wahl.

* **Gut**, weil React es ermöglicht, wiederverwendbare Komponenten zu erstellen, was die Wartbarkeit und Erweiterbarkeit des Projekts fördert.
* **Gut**, weil die React-Community viele Lösungen und Bibliotheken bietet, die die Entwicklung beschleunigen (z.B. React-Dropzone für Drag-and-Drop).
* **Gut**, weil Reacts Virtual DOM eine gute Performance bei der Aktualisierung der Benutzeroberfläche ermöglicht.
* **Schlecht**, weil React eine zusätzliche Build- und Konfigurationsphase (z.B. mit Webpack und Babel) erfordert, was für kleinere Projekte eine gewisse Komplexität hinzufügt.
* **Schlecht**, weil die Lernkurve für Anfänger im Vergleich zu anderen Frameworks wie Vue.js etwas steiler sein kann.

### Confirmation

Wie stellen wir sicher, dass die Entscheidung, React zu verwenden, auch wirklich umgesetzt wird?

* **Code-Überprüfung:** Der Code wird regelmäßig im Team überprüft, um sicherzustellen, dass wir die React-Standards einhalten und der Code gut strukturiert bleibt.

* **Benutzeroberflächen-Test:** Die Benutzeroberfläche wird getestet, um sicherzustellen, dass sie einfach zu bedienen ist und alles funktioniert.

* **Überprüfung der Anforderungen:** Wir vergleichen die Entscheidung mit den ursprünglichen Anforderungen des Projekts, um sicherzustellen, dass sie zu den Zielen passt.

## Pros and Cons of the Options

### React

**Pro**
* Weit verbreitet und gut dokumentiert
* **Komponentenbasiert und Skalierbarkeit**: React teilt die Anwendung in kleine, wiederverwendbare Komponenten, was den Code sauber und wartbar hält.
* **Interaktive Benutzeroberflächen**: React bietet eine einfache Möglichkeit, komplexe und interaktive UI-Elemente zu erstellen

**Contra**
* **Komplexität für kleinere Projekte**: Wenn das Projekt klein bleibt, könnte React unnötig komplex sein und mehr Aufwand verursachen als nötig.
* **Erfordert zusätzliche Tools**: Für eine vollständige Entwicklung benötigen wir zusätzliche Tools wie Webpack und Babel, was den initialen Aufwand erhöht.

### Vue.js

**Pro**
* **Einfachere Integration und Setup:** Vue.js lässt sich schnell in bestehende Projekte integrieren und ist besonders gut für kleinere bis mittelgroße Anwendungen geeignet
* weniger umfassend als React

**Contra**
* weniger verbreitet
* schwieriger zu skalieren


### Backend

## Datenbank

Entscheidung für H2 als Datenbank

### Context and Problem Statement
Für die Entwicklung einer Webanwendung, die Datei-Uploads, Optimierungen und Benachrichtigungen verwaltet, wird eine Datenbank benötigt. Diese muss benutzer- und dateibezogene Informationen speichern, einschließlich Komprimierungsstatus, Guthabenverwaltung und Zugriffsdaten. Die Anforderungen an die Datenbank umfassen eine einfache Einrichtung, effiziente Datenverwaltung und die Möglichkeit, lokal oder eingebettet betrieben zu werden. Da die Anwendung vorerst keine hohen Anforderungen an Skalierbarkeit und Verfügbarkeit hat, liegt der Fokus auf einfacher Handhabung und schneller Entwicklung.

### Decision Drivers
* Einfachheit: Die Datenbank sollte schnell eingerichtet und einfach zu verwenden sein.
* Integration: Die Datenbank muss sich problemlos in Spring Boot integrieren lassen.
* Leichtgewicht: Eine schlanke Lösung wird bevorzugt, um Entwicklungszeit und Ressourcenverbrauch zu minimieren.
* Persistenz: Die Daten müssen auch nach dem Neustart der Anwendung verfügbar sein.
* Flexibilität: Sie sollte für spätere Anpassungen oder Migrationen geeignet sein.

### Considered Options
* MySQL – Eine relationale Open-Source-Datenbank, die weit verbreitet und gut dokumentiert ist.
* PostgreSQL – Eine fortschrittliche relationale Datenbank, bekannt für ihre umfangreichen Funktionen und ACID-Konformität.
* MongoDB – Eine NoSQL-Datenbank, die flexibel ist und für unstrukturierte Daten verwendet werden kann.
* H2 (im Dateimodus): Eine leichtgewichtige relationale Datenbank, die in Java-Anwendungen eingebettet werden kann.

### Decision Outcome
**Chosen option:** Die H2-Datenbank, da diese eine schlanke und unkomplizierte Lösung für die Entwicklung und lokale Tests der Webanwendung bietet. Sie ermöglicht eine schnelle Entwicklung, ist einfach in Spring Boot zu integrieren und speichert Daten persistent in einer Datei. H2 ist ideal für Prototypen oder kleinere Projekte, bei denen Skalierbarkeit und komplexe Datenbankanforderungen keine Priorität haben.

**Gut, weil:**
* Einfachheit: Keine zusätzliche Installation oder Konfiguration eines Datenbankservers erforderlich.
* Integration: Nahtlose Unterstützung in Spring Boot mit minimalem Aufwand.
* Persistenz: Daten werden lokal in einer Datei gespeichert und bleiben auch nach einem Neustart erhalten.
* Leichtgewichtig: Ressourcenschonend und ideal für Entwicklungs- und Testumgebungen.
* Flexibilität: Spätere Migration zu einer anderen Datenbank ist möglich, da H2 SQL-Standards unterstützt.

**Schlecht, weil:**
* Leistungsgrenzen: Bei datenintensiven Anwendungen kann die Performance beeinträchtigt sein.
* Eingeschränkte Funktionen: Im Vergleich zu MySQL oder PostgreSQL fehlen erweiterte Features wie umfassende Benutzer- und Berechtigungsverwaltung.

### Confirmation
Wie stellen wir sicher, dass die Entscheidung für MySQL erfolgreich umgesetzt wird?

* Integrationstests: Die Datenbankintegration wird mit Spring Boot getestet, um sicherzustellen, dass alle Abfragen und Transaktionen korrekt funktionieren.
* Persistenzprüfung: Überprüfen, dass die Daten auch nach einem Neustart der Anwendung erhalten bleiben.
* Migrationstests: Die Datenbankstruktur wird so gestaltet, dass eine spätere Migration zu MySQL oder PostgreSQL möglich ist.

### Pros and Cons of the Options
**MySQL**
Wie stellen wir sicher, dass die Entscheidung für MySQL erfolgreich umgesetzt wird?
* Begrenzte erweiterte Funktionen
* Performance bei extrem großen Datenmengen begrenzt


**H2 (im Dateimodus)**

**Pro:**
* Einfache Einrichtung und Nutzung.
* Keine zusätzliche Softwareinstallation erforderlich.
* Perfekt für lokale Tests und kleine Projekte.

**Contra:**
* Nicht für große Datenmengen oder Produktionsumgebungen geeignet.
* Eingeschränkte Funktionalität im Vergleich zu MySQL oder PostgreSQL.

**PostgreSQL**

**Pro**
Wie stellen wir sicher, dass die Entscheidung für MySQL erfolgreich umgesetzt wird?
**Contra**

* Nicht geeignet für stark relationale Daten
* Erfordert oft eine neue Denkweise