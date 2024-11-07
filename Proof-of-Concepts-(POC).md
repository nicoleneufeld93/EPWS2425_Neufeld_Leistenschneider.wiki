## Dateikomprimierung
**Beschreibung/Ziel:** Die Dateien (Bilder/Videos/Audios) müssen sich effizient komprimieren lassen, ohne merklich an Qualität zu verlieren.
<br><br>**Umsetzung:** Eine kleine Anwendung oder Skript, welche die Dateien in verschiedene Größen komprimiert. Testen, wie sehr komprimiert wurde und die Dateien auf Qualität überprüfen.

## Zugrifflinks
**Beschreibung/Ziel:** Die Zugriffslinks für die Nutzer sollen für jeden Kunden generiert und verwaltet werden können.
<br><br>**Umsetzung:** Ein Skript, welches Links für verschiedene Testbenutzer mit unterschiedlichen Einstellungen erstellt. Hier müssen die Links sich unterscheiden und die Parameter verändert werden können.

## Guthabensystem
**Beschreibung/Ziel:** Das System muss verlässlich mit den Limits der Anzahl und Größe der Dateien arbeiten.
<br><br>**Umsetzung:** Ein Guthabensystem, welches gegenrechnet, ob noch genug Guthaben für die Anzahl der hochgeladenen Dateien verfügbar ist und die Dateigröße untersucht. Falls nicht, muss eine Fehlermeldung ausgegeben werden.

## große Dateien und gleichzeitige Systemzugriffe
**Beschreibung/Ziel:** Das System muss auch gleichzeitige Systemzugriffe und Uploads von mehreren größeren Dateien gleichzeitig verarbeiten können.
<br><br>**Umsetzung:** Mehrere Testbenutzer laden gleichzeitig eine Anzahl von Dateien hoch, womit geprüft werden kann, ob das System dieser Menge stand hält.

## Benachrichtigung an Benutzer senden
**Beschreibung/Ziel:** Nach Upload und Komprimierung muss der Benutzer eine Benachrichtigung erhalten, dass diese abgeschlossen sind.
<br><br>**Umsetzung:** Upload einer oder mehrerer Dateien eines Testnutzers mit Komprimierung und Überprüfung, ob es eine Benachrichtigung gibt.

## Abbruch Funktion beim Upload
**Beschreibung/Ziel:** Der Nutzer muss während des Uploads entscheiden können, diese Dateien doch nicht mehr hochzuladen oder danach auszusortieren.
<br><br>**Umsetzung:** Upload mehrerer Dateien eines Testnutzers und Test, ob der Upload abgebrochen werden kann oder nach dem Upload die Dateien noch verändert werden können.