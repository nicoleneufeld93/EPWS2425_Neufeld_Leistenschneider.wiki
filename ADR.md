<>---
status: accepted
date: 16.01.2025
decision-makers: Nicole Neufeld
---

# Entscheidung für Vanilla Code anstelle von React

## Context and Problem Statement

Im Rahmen eines Uni-Projekts wird eine CMS-Webseite entwickelt, die es Nutzern ermöglicht, Dateien hochzuladen, zu optimieren und die optimierten Dateien herunterzuladen. Die Webseite muss ein Admin-Dashboard enthalten, um Presets auszuwählen, Links zu generieren und die Dateioptimierung zu verwalten. Zudem muss die Seite interaktive Funktionen wie Drag-and-Drop und die Anzeige von Statusmeldungen bieten. Es muss ein Framework ausgewählt werden, das für diese interaktive Benutzeroberfläche geeignet ist.

## Decision Drivers

* Die Benutzeroberfläche sollte intuitiv und einfach zu bedienen sein, um ein gutes Nutzererlebnis zu gewährleisten.
* Funktionen wie Drag-and-Drop und Dateimanipulationen benötigen keine umfangreiche Framework-Abstraktion und sollten ohne viel Overhead realisiert werden.
* Eine einfache, wartbare Codebasis ohne unnötige Komplexität ist wichtig, um das Projekt effizient umzusetzen.
* Der Verzicht auf unnötige Tools und Build-Prozesse hilft, den Fokus auf die Kernfunktionalitäten zu legen und den Entwicklungsaufwand zu minimieren.

## Considered Options

* **React** – Ein populäres JavaScript-Framework, das auf Komponenten basiert und eine gute Unterstützung für die Entwicklung interaktiver und zustandsgesteuerter UIs bietet.
* **Vanilla Code** – Verwendung von reinem HTML, CSS und JavaScript, ohne zusätzliche Frameworks oder Bibliotheken.

## Decision Outcome

CGewählte Option: **Vanilla Code** (HTML, CSS und JavaScript), da dies am besten zu den spezifischen Anforderungen des Projekts passt. Für eine einfache Single-Page-Anwendung ohne komplexe Logik ist Vanilla Code aufgrund der geringen Komplexität die bessere Wahl.

* **Gut**, weil Vanilla Code keine zusätzlichen Bibliotheken oder Build-Prozesse erfordert, was die Komplexität reduziert und die Ladezeit der Seite verbessert.
* **Gut**, weil der Code klein und übersichtlich bleibt, was die Wartbarkeit und Erweiterbarkeit fördert.
* **Schlecht**, weil der Entwicklungsprozess für bestimmte interaktive Funktionen (wie Drag-and-Drop) etwas mehr Aufwand erfordert als in einem Framework, das solche Funktionen direkt unterstützt.

### Confirmation

Wie stellen wir sicher, dass die Entscheidung für Vanilla Code auch wirklich umgesetzt wird?

* **Code-Überprüfung:** Der Code wird regelmäßig im Team überprüft, um sicherzustellen, dass die grundlegenden JavaScript- und DOM-Manipulationen effektiv und wartbar sind.
* **Benutzeroberflächen-Test:** Die Benutzeroberfläche wird getestet, um sicherzustellen, dass sie einfach zu bedienen ist und alle Funktionen wie Upload, Statusanzeigen und Drag-and-Drop wie gewünscht funktionieren.
* **Überprüfung der Anforderungen:** Wir vergleichen die Entscheidung mit den ursprünglichen Anforderungen des Projekts, um sicherzustellen, dass sie zu den Zielen passt und die Nutzung von Vanilla Code keine unnötige Einschränkung darstellt.

## Pros and Cons of the Options

### Vanilla Code

**Pro**
* **Keine zusätzliche Komplexität:** Es wird keine zusätzliche Bibliothek oder Framework benötigt, was die Anwendung leichter und schneller macht.
* **Bessere Kontrolle:** Man kann die Interaktivität und Funktionalität genau nach Bedarf gestalten.
* **Schneller Einstieg:** Es sind keine externen Tools wie Webpack oder Babel erforderlich, was die Setup-Zeit minimiert.
* **Einfachere Wartung:** Der Code bleibt einfach und leicht nachvollziehbar, da keine externen Abstraktionen oder Konventionen von Frameworks vorhanden sind.

**Contra**
* **Mehr Entwicklungsaufwand für Interaktivität:** Bestimmte Features wie Drag-and-Drop oder Statusanzeigen müssen selbstständig implementiert werden, was zusätzlichen Aufwand bedeutet.
* **Weniger Flexibilität bei großen Erweiterungen:** Wenn das Projekt in Zukunft stark wächst, könnte es schwieriger sein, die Struktur mit reinem Vanilla Code zu skalieren, da moderne Frameworks viele nützliche Tools (wie State-Management) bereits bieten.

### React

**Pro**
* **Wiederverwendbare Komponenten:** React bietet eine komponentenbasierte Struktur, die es leicht macht, wiederverwendbare UI-Elemente zu erstellen.
* **Große Community und Ökosystem:** Zahlreiche Bibliotheken und Lösungen (wie React-Dropzone) helfen, gängige Anforderungen schnell umzusetzen.
* **Virtual DOM für Performance:** React optimiert die Benutzeroberfläche und minimiert unnötige DOM-Manipulationen, was die Performance steigern kann.

**Contra**
* **Erhöhte Komplexität für kleinere Projekte:** React bringt zusätzliche Komplexität mit sich, die für dieses Projekt nicht notwendig ist.
* **Zusätzliche Build-Tools erforderlich:** React benötigt Tools wie Webpack und Babel, was für ein einfaches CMS unnötig viel Setup und Konfiguration bedeutet.




Im Rahmen eines Uni-Projekts wird eine CMS-WebseiteWebseite entwickelt, die es Nutzern ermöglicht, Dateien hochzuladen, zu optimieren und die optimierten Dateien herunterzuladen. Die Webseite muss ein Admin-Dashboard enthalten, um Presets auszuwählen, Links zu generieren und die Dateioptimierung zu verwalten. Zudem muss die Seite interaktive Funktionen wie Drag-and-Drop und die Anzeige von Statusmeldungen bieten. Es muss ein Framework ausgewählt werden, das für diese interaktive Benutzeroberfläche geeignet ist.

Decision Drivers
Die Benutzeroberfläche sollte intuitiv und einfach zu bedienen sein, um ein gutes Nutzererlebnis zu gewährleisten.
Funktionen wie Drag-and-Drop erfordern eine schnelle und effiziente Verwaltung des UI-Zustands.
Es sollte einfach sein, das System in Zukunft mit weiteren Features zu erweitern.
Ein gutes Ökosystem und eine starke Community helfen bei der Lösung von Problemen und der schnellen Umsetzung von Ideen.
weniger verbreitet
schwieriger zu skalieren
Backend
Context and Problem Statement
Im Rahmen eines Projekts wird eine Webanwendung entwickelt, die Nutzern ermöglicht, Dateien hochzuladen, zu optimieren und herunterzuladen. Das Backend muss sicher, leistungsfähig und skalierbar sein, um mehrere gleichzeitige Zugriffe sowie die Verarbeitung großer Dateien zu unterstützen. Zusätzlich werden Funktionen wie Benachrichtigungen und die Verwaltung eines Guthabensystems benötigt. Es muss ein Framework gewählt werden, das die Entwicklung dieser komplexen Backend-Funktionen erleichtert und zukunftssicher ist.

Decision Drivers
Das Framework sollte zuverlässig und stabil sein, um umfangreiche Datenverarbeitungsprozesse zu bewältigen.
Es sollte sicher sein, insbesondere bei der Datenverarbeitung.
Skalierbarkeit ist entscheidend, um wachsende Anforderungen und gleichzeitige Benutzerzugriffe zu unterstützen.
Die Integration von Datenbanken und APIs sollte einfach sein.
Considered Options
Spring Boot – Ein Framework für Java, das schnelle Entwicklung und Integration durch Konventionen über Konfiguration ermöglicht.
Django – Ein Python-Framework, das eine schnelle Entwicklung und integrierten Sicherheitsmechanismen bietet.
Node.js mit Express – Ein leichtgewichtiges, asynchrones Framework für JavaScript, das sich gut für flexible Anwendungen eignet.
Decision Outcome
Chosen option: Java mit Spring Boot, da es die Anforderungen des Projekts in Bezug auf Stabilität und Skalierbarkeit optimal erfüllt. Es bietet eine starke Grundlage für die Verarbeitung großer Datenmengen und gleichzeitiger Benutzerzugriffe. Mit der Integration von APIs und Datenbankunterstützung ist Spring Boot ideal für dieses Projekt geeignet.

Gut, weil:

Leistungsstark und stabil: Spring Boot ermöglicht eine effiziente, stabile Backend-Entwicklung.
Skalierbarkeit: Spring Boot ist geeignet für Anwendungen, die wachsen oder mehrere Instanzen ausführen müssen.
Große Community und Ökosystem: Viele Bibliotheken, Plugins und Support-Optionen sind verfügbar.
Modularität: APIs, Services und andere Funktionalitäten können leicht integriert werden.
Schlecht, weil:

Steilere Lernkurve: Die Einstiegshürde in Spring Boot ist höher im Vergleich zu anderen Frameworks. Größerer Ressourcenverbrauch: Java-Anwendungen sind tendenziell speicherintensiver als Frameworks wie Node.js. Overhead für kleinere Projekte: Spring Boot könnte überdimensioniert sein, wenn nur wenige Funktionen benötigt werden.
Confirmation
Wie stellen wir sicher, dass die Entscheidung für Spring Boot erfolgreich umgesetzt wird?

Regelmäßige Code-Reviews: Der Code wird regelmäßig überprüft.
Testing: Unit- und Integrationstests sichern die korrekte Implementierung von Funktionen.
Performance-Tests: Die Leistungsfähigkeit wird unter Last geprüft.
Vergleich mit Anforderungen: Das System wird regelmäßig mit den ursprünglichen Projektzielen abgeglichen.
Pros and Cons of the Options
Spring Boot

Pro

Leistungsstark, sicher, skalierbar
Große Community und Dokumentation
Modularität
Contra

Steilere Lernkurve
Ressourcenintensiv
Django

Pro

Schnelle Entwicklung dank Python
Eingebaute Sicherheitsfunktionen
Contra

Performance-Limitierungen bei größeren Anwendungen
Node.js mit Express

Pro

Leichtgewichtig und flexibel
Gut für Echtzeitanwendungen
Contra

Schwächer bei speicherintensiven Prozessen
Asynchronität kann komplex sein
Datenbank
Entscheidung für MySQL als Datenbank

Context and Problem Statement
Für die Entwicklung einer Webanwendung, welche Datei-Uploads, Optimierungen und Benachrichtigungen verwaltet, wird eine Datenbank benötigt, die zuverlässig und effizient Daten speichern und abrufen kann. Die Datenbank muss benutzer- und dateibezogene Informationen, einschließlich Komprimierungsstatus, Guthabenverwaltung und Zugriffsdaten sicher speichern. Sie sollte skalierbar sein, um wachsende Anforderungen zu bewältigen, und leicht mit dem Backend integriert werden können.

Decision Drivers
Zuverlässigkeit und Stabilität: Die Datenbank muss stabil und ausfallsicher sein, um Datenverluste zu vermeiden.
Skalierbarkeit: Die Datenbank sollte in der Lage sein, mit zunehmender Datenmenge und Benutzeranzahl mitzuwachsen.
Kompatibilität: Die Datenbank sollte sich problemlos mit dem gewählten Backend-Framework (Spring Boot) integrieren lassen.
Performance: Die Datenbank muss schnelle Lese- und Schreiboperationen für datenintensive Anwendungen bieten.
Considered Options
MySQL – Eine relationale Open-Source-Datenbank, die weit verbreitet und gut dokumentiert ist.
PostgreSQL – Eine fortschrittliche relationale Datenbank, bekannt für ihre umfangreichen Funktionen und ACID-Konformität.
MongoDB – Eine NoSQL-Datenbank, die flexibel ist und für unstrukturierte Daten verwendet werden kann.
Decision Outcome
Chosen option: MySQL, da es die beste Balance zwischen Leistung, Zuverlässigkeit und Einfachheit bietet. MySQL ist ein bewährter Standard für relationale Datenbanken und lässt sich nahtlos mit Spring Boot integrieren. Es eignet sich ideal für strukturierte Daten und unterstützt alle wesentlichen Anforderungen des Projekts, einschließlich Benutzerdatenverwaltung, Statusverfolgung und Transaktionssicherheit.

Gut, weil:

Einfach und zuverlässig: MySQL ist leicht zu konfigurieren und bietet eine stabile Grundlage für relationale Daten.
Optimiert für Webanwendungen: MySQL ist bekannt für seine Leistung in datenintensiven Anwendungen.
Skalierbarkeit: Unterstützt vertikale und horizontale Skalierung, wenn die Anforderungen steigen.
Schlecht, weil:

Begrenzte fortgeschrittene Funktionen: Im Vergleich zu Anderen fehlen einige erweiterte Funktionen, wie z. B. komplexere Abfragen
Performance bei extrem großen Datenmengen: Kann bei sehr großen Datensätzen und extremen Workloads an Grenzen stoßen.
Schwächer bei NoSQL-ähnlichen Anforderungen: Für nicht-relationale oder flexible Datenstrukturen wäre MongoDB besser geeignet.
Confirmation
Wie stellen wir sicher, dass die Entscheidung für MySQL erfolgreich umgesetzt wird?

Integrationstests: Die Datenbankintegration wird mit Spring Boot getestet, um sicherzustellen, dass alle Abfragen und Transaktionen korrekt funktionieren.
Lasttests: Die Datenbank wird unter verschiedenen Bedingungen getestet, um ihre Performance zu überprüfen.
Vergleich mit Anforderungen: Die Datenbank wird regelmäßig mit den ursprünglichen Anforderungen abgeglichen.
Pros and Cons of the Options
MySQL

Pro

Einfach zu verwenden
Starke Community und Dokumentation
Optimiert für Webanwendungen
Contra

Begrenzte erweiterte Funktionen
Performance bei extrem großen Datenmengen begrenzt
PostgreSQL

Pro

Mächtige Funktionen und Erweiterbarkeit
Sehr robust
Contra

Steilere Lernkurve
Komplexität für einfache Projekte könnte unnötig sein
MongoDB

Pro

Flexibilität für unstrukturierte Daten
Hohe Skalierbarkeit
Contra

Nicht geeignet für stark relationale Daten
Erfordert oft eine neue Denkweise