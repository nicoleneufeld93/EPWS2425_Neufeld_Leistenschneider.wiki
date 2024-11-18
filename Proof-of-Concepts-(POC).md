# Proof of Concepts
## Dateikomprimierung

**Beschreibung:**

Das Ziel ist die Entwicklung einer Methode zur effizienten Komprimierung von Mediendateien (Bilder, Videos, Audiodateien). Die Dateien sollen so verkleinert werden, dass sie weniger Speicherplatz beanspruchen und schneller hoch- oder heruntergeladen werden können, ohne dass die Qualität merklich beeinträchtigt wird. Ein Skript wird erstellt, welches Mediendateien in verschiedene Größen komprimiert. Anschließend werden die komprimierten Dateien auf Qualität getestet, um zu prüfen, ob die Komprimierung den gewünschten Anforderungen entspricht.

_Hier noch weitere Recherche, um wie viel Prozent reduziert werden muss/kann_

**Exit-Kriterien:** 
* Die Dateien werden erfolgreich komprimiert, wobei die Dateigröße um mindestens ?? % reduziert wird.
* Die Qualität der Medien bleibt für den Endnutzer subjektiv unverändert.
* Die Komprimierung dauert für Dateien unter ?? MB nicht länger als ?? Sekunden.

**Fail-Kriterien:**
* Die Qualität der Dateien leidet deutlich.
* Die Komprimierung reduziert die Dateigröße nur minimal, sodass der Speicherbedarf nicht spürbar sinkt.
* Der Komprimierungsprozess ist zu langsam, insbesondere für größere Dateien.

**Fallbacks:**
* Alternative Ansätze: Wenn die benutzten Algorithmen/Librarys nicht die gewünschten Ergebnisse liefern, können alternative Ansätze zur Lösung getestet werden.
* Umwandlung: Falls die Qualität bei starker Komprimierung leidet, kann eine Kombination aus Komprimierung und Änderung des Dateiformats getestet werden.
* externe Tools: Wenn die Entwicklung nicht die gewünschten Ergebnisse liefert, können für spezifische Fälle externe Tools zur Komprimierung verwendet werden.


## Zugrifflinks
**Beschreibung:** 

Das Ziel ist die Entwicklung eines Systems, welches individuelle Zugriffslinks für jeden Nutzer generieren und verwalten kann. Die Links müssen ermöglichen, Benutzeranpassungen (z. B. Dateilimits, Nutzungszeit, Optimierungsparameter) festzulegen. Jeder Endnutzer erhält einen personalisierten Link, welcher auf seine Wünsche individuelle Einstellungen bereitstellt. Ein Prototyp wird erstellt, welcher Zugriffslinks mit unterschiedlichen Parametern generiert und diese für verschiedene Testbenutzer bereitstellt. Die Funktionalität der Links wird überprüft, um sicherzustellen, dass die gewünschten Parameter korrekt umgesetzt werden.

**Exit-Kriterien:**
* Zugriffslinks können für Testnutzer mit korrekten Parametern generiert und verändert werden.
* Die Links ermöglichen den Zugriff auf die vorgesehenen Einstellungen.
* Es wird sichergestellt, dass die Parameter für jeden Link korrekt zugeordnet werden.
* Die Links sind abgesichert und die Endnutzer können keinen Zugriff auf andere Inhalte erlangen.

**Fail-Kriterien:**
* Zugriffslinks können nicht eindeutig generiert werden und die Parameter funktionieren nicht korrekt.
* Die Links erlauben Zugriff auf Inhalte oder Einstellungen, die nicht für den jeweiligen Endnutzer bestimmt sind.
* Die Verwaltung der Links ist nicht möglich, z.B. das Löschen oder Ändern der Parameter nach der Generierung.

**Fallbacks:**
* Externe Link-Management-Dienste: Falls die Eigenentwicklung nicht funktioniert, könnten bestehende Lösungen wie Bitly-APIs genutzt werden, um Links mit zusätzlichen Parametern zu generieren.
* andere Authentifizierung: Statt der Überprüfung des Links könnte ein Token System eingesetzt werden, bei dem die Benutzerrechte serverseitig geprüft werden.
* Datenbank: Falls Parameter nicht korrekt über Links überprüft werden können, kann eine Datenbank genutzt werden, welche die Links mit den gewünschten Parametern verbindet.
* Fallback-Links: Als Übergangslösung können Standardlinks mit minimaler Anpassung eingesetzt werden, bis die individuelle Generierung funktioniert.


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

# alte Versionen
## Dateikomprimierung
**Beschreibung/Ziel:** Die Dateien (Bilder/Videos/Audios) müssen sich effizient komprimieren lassen, ohne merklich an Qualität zu verlieren.
<br><br>**Umsetzung:** Eine kleine Anwendung oder Skript, welche die Dateien in verschiedene Größen komprimiert. Testen, wie sehr komprimiert wurde und die Dateien auf Qualität überprüfen.

## Zugrifflinks
**Beschreibung/Ziel:** Die Zugriffslinks für die Nutzer sollen für jeden Kunden generiert und verwaltet werden können.
<br><br>**Umsetzung:** Ein Skript, welches Links für verschiedene Testbenutzer mit unterschiedlichen Einstellungen erstellt. Hier müssen die Links sich unterscheiden und die Parameter verändert werden können.