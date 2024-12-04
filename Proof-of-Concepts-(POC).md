# Proof of Concepts
## Dateikomprimierung von Bilddateien

**Beschreibung**
Das Ziel ist die Entwicklung einer Methode zur effizienten Komprimierung von Bilddateien. Die Bilder sollen so verkleinert werden, dass die Dateigröße reduziert wird, während die visuelle Qualität erhalten bleibt. Ein Prototyp wird erstellt, der gängige Bildformate (z. B. JPEG, PNG) verarbeitet und die Ergebnisse hinsichtlich Qualität und Dateigröße prüft.

**Exit-Kriterien**
* Die Dateigröße wird merklich reduziert.
* Die visuelle Qualität bleibt subjektiv unverändert (keine sichtbaren Artefakte).
* Die Komprimierung dauert für typische Bildgrößen nicht unverhältnismäßig lange.
* Die komprimierten Bilder sind in gängigen Browsern und Programmen kompatibel.

**Fail-Kriterien**
* Sichtbare Verluste in der Bildqualität treten auf.
* Die Komprimierung führt nicht zu einer wahrnehmbaren Reduktion der Dateigröße.
* Die Komprimierung ist zeitaufwändig oder führt zu Fehlern bei speziellen Formaten.

**Fallbacks**
* Formatwechsel: Einsatz alternativer Formate zur effizientere Komprimierung.
* Adaptive Algorithmen: Verwendung dynamischer Komprimierungsalgorithmen, die je nach Bildinhalt die Qualität anpassen.
* Externe Tools: Nutzung etablierter Lösungen für spezifische Optimierungen.
## Dateikomprimierung von Videodateien


**Beschreibung**

Das Ziel ist die Entwicklung einer Methode zur effizienten Komprimierung von Videodateien. Die Videos sollen so verkleinert werden, dass sie weniger Speicherplatz beanspruchen und schneller hoch- oder heruntergeladen werden können, ohne dass die sichtbare Qualität merklich beeinträchtigt wird. Ein Prototyp wird erstellt, der Videodateien mit verschiedenen Codecs (z. B. H.264, H.265) und Bitraten verarbeitet. Die komprimierten Videos werden auf Qualität, Dateigröße und Kompatibilität getestet.

**Exit-Kriterien**
* Die Dateigröße wird signifikant reduziert.
* Die sichtbare Qualität des Videos bleibt für den Endnutzer subjektiv unverändert.
* Die Komprimierung dauert für typische Videogrößen nicht unverhältnismäßig lange.
* Die komprimierten Videos sind in gängigen Playern und Plattformen kompatibel.

**Fail-Kriterien**
* Die Videoqualität weist deutliche Verzerrungen auf.
* Die Komprimierung führt nicht zu einer großen Reduktion der Dateigröße.
* Die Komprimierung ist zeitaufwändig oder verursacht Fehler bei großen Dateien.

**Fallbacks:**
* Alternative Ansätze: Wenn die benutzten Algorithmen/Librarys nicht die gewünschten Ergebnisse liefern, können alternative Ansätze zur Lösung getestet werden.
* Umwandlung: Falls die Qualität bei starker Komprimierung leidet, kann eine Kombination aus Komprimierung und Änderung des Dateiformats getestet werden.
* externe Tools: Wenn die Entwicklung nicht die gewünschten Ergebnisse liefert, können für spezifische Fälle externe Tools zur Komprimierung verwendet werden.

## Dateikomprimierung von Audiodateien

**Beschreibung**

Das Ziel ist die Entwicklung einer Methode zur effizienten Komprimierung von Audiodateien. Die Audiodateien sollen so optimiert werden, dass die Dateigröße reduziert wird, während die Klangqualität für den Endnutzer erhalten bleibt. Ein Prototyp wird erstellt, der verschiedene Audioformate (z. B. MP3, AAC) und Bitraten verwendet. Die Ergebnisse werden hinsichtlich Qualität, Kompatibilität und Reduktion der Dateigröße geprüft.

**Exit-Kriterien**
* Die Dateigröße wird merklich reduziert.
* Die Klangqualität bleibt für den Endnutzer subjektiv unverändert.
* Die Komprimierung dauert für typische Audiodateien nicht unverhältnismäßig lange.
* Die komprimierten Dateien sind in gängigen Playern kompatibel.

**Fail-Kriterien**
* Die Audioqualität weist hörbare Verzerrungen oder Verluste auf.
* Die Komprimierung führt nicht zu einer wahrnehmbaren Reduktion der Dateigröße.
* Die Komprimierung ist zeitaufwändig oder verursacht Fehler bei größeren Audiodateien.

**Fallbacks**
* Alternative Komprimierungsalgorithmen: Einsatz verlustfreier Formate, wenn die Komprimierung nicht ausreicht.
* Bitraten-Optimierung: Anpassung der Bitrate, um die Balance zwischen Dateigröße und Qualität zu verbessern.
* Externe Tools: Verwendung von spezialisierten Tools für komplexe Anforderungen.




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

* andere Authentifizierung: Statt der Überprüfung des Links könnte ein Token System eingesetzt werden, bei dem die Benutzerrechte serverseitig geprüft werden.
* Datenbank: Falls Parameter nicht korrekt über Links überprüft werden können, kann eine Datenbank genutzt werden, welche die Links mit den gewünschten Parametern verbindet.
* Fallback-Links: Als Übergangslösung können Standardlinks mit minimaler Anpassung eingesetzt werden, bis die individuelle Generierung funktioniert.

## Guthabensystem
**Beschreibung**

Das Ziel ist die Entwicklung eines Guthabensystems, welches die Anzahl und Größe der hochgeladenen Dateien pro Nutzer überwacht. Das System soll überprüfen, ob das verbleibende Guthaben eines Nutzers ausreicht, um die aktuellen Uploads zu akzeptieren. Falls die Limits für die Dateianzahl oder -größe überschritten werden, wird eine Fehlermeldung ausgegeben. Das Guthaben soll nach jedem Upload automatisch aktualisiert werden.
Ein Prototyp wird entwickelt, der diese Berechnungen durchführt und den Nutzern Rückmeldungen in Echtzeit liefert, wenn ihre Uploadmöglichkeiten ausgeschöpft sind.

**Exit-Kriterien**
* Das Guthaben des Nutzers wird korrekt gegen die hochgeladenen Dateien verrechnet.
* Überschreitungen der Limits führen zuverlässig zu einer Fehlermeldung und verhindern den Upload.
* Das System ist in der Lage, unterschiedliche Limits für verschiedene Nutzer korrekt zu berücksichtigen.
* Das Guthabensystem aktualisiert sich nach jedem Upload automatisch und ohne Verzögerung.

**Fail-Kriterien**
* Das System verrechnet das Guthaben nicht korrekt (z. B. erlaubt es Uploads trotz ausgeschöpftem Guthaben).
* Fehlermeldungen werden nicht ausgegeben oder sind ungenau/unverständlich.
* Das Guthabensystem reagiert zu langsam oder stürzt bei großen Datenmengen ab.
* Es treten Fehler bei Nutzern mit individuell definierten Limits auf.

**Fallbacks**
* Manuelles Guthabenmanagement: Implementierung einer einfacheren Version, bei der das Guthaben manuell durch den Administrator angepasst werden kann, bis das automatische System zuverlässig funktioniert.
* Schrittweises Hochladen: Nutzer können Dateien einzeln hochladen, und das Guthaben wird nach jedem Upload erneut geprüft.
* Limit-Benachrichtigungen: Statt Uploads zu blockieren, wird der Nutzer bei Überschreitung gewarnt und die Dateien für spätere manuelle Genehmigung durch einen Admin bereitgestellt.



## große Dateien und gleichzeitige Systemzugriffe

**Beschreibung**

Das Ziel ist die Entwicklung eines Systems, welches zuverlässig mehrere große Dateien gleichzeitig verarbeiten kann, auch wenn diese von verschiedenen Benutzern hochgeladen werden. Das System soll Lastspitzen bewältigen und sicherstellen, dass die parallelen Uploads stabil und fehlerfrei funktionieren. Die Performance und Stabilität werden unter realistischen Belastungsszenarien getestet.
Ein Prototyp wird entwickelt, bei dem mehrere Testbenutzer gleichzeitig verschiedene Dateien hochladen, um die Systemleistung, Geschwindigkeit und Fehleranfälligkeit zu überprüfen. Dabei werden auch Szenarien mit besonders großen Dateien simuliert.

**Exit-Kriterien**
* Das System verarbeitet parallele Uploads stabil, ohne dass es zu Abstürzen oder Verzögerungen kommt.
* Große Dateien können fehlerfrei hochgeladen und verarbeitet werden.
* Die Uploadgeschwindigkeit ist selbst bei parallelen Zugriffen für die Nutzer akzeptabel.
* Das System bleibt reaktionsfähig und erlaubt weiterhin die Nutzung anderer Funktionen während der Uploads.

**Fail-Kriterien**
* Das System stürzt ab oder funktioniert nicht mehr zuverlässig bei mehreren gleichzeitigen Zugriffen.
* Uploads großer Dateien werden abgebrochen oder stark verlangsamt.
* Parallele Zugriffe führen zu Fehlern in der Dateiverarbeitung (z. B. Datenverlust oder fehlerhafte Dateien).
* Die Systemreaktionszeit verschlechtert sich merklich für andere Nutzerfunktionen.

**Fallbacks**
* Warteschlange: Einführung eines Warteschlangensystems, um parallele Uploads zu regulieren und nacheinander zu verarbeiten, wenn die Systemkapazität überschritten wird.
* Skalierung der Serverleistung: Temporäre Skalierung der Serverressourcen, um Lastspitzen besser zu bewältigen.
* Dateiteilung: Große Dateien werden in kleinere Teile aufgeteilt, um den Upload zu erleichtern und den Ressourcenbedarf gleichmäßiger zu verteilen.


## Benachrichtigung an Benutzer senden
**Beschreibung**

Das Ziel ist die Implementierung eines Systems, welches Benutzern nach Abschluss des Upload- und Komprimierungsprozesses automatisch eine Benachrichtigung sendet. Diese Benachrichtigung soll den Nutzer darüber informieren, dass die Dateien erfolgreich verarbeitet wurden und zum Download bereitstehen. Der Prototyp wird mit Testnutzern erprobt, um sicherzustellen, dass Benachrichtigungen korrekt und zeitnah ausgelöst werden.

**Exit-Kriterien**
* Nach jedem abgeschlossenen Upload und der Komprimierung erhält der Nutzer eine Benachrichtigung.
* Die Benachrichtigung enthält alle relevanten Informationen, z. B. den Status der Verarbeitung und den Link zum Download.
* Die Benachrichtigung wird über verschiedene Kanäle oder im System-Dashboard angezeigt.
* Die Benachrichtigung wird zuverlässig und ohne Verzögerungen ausgelöst.

**Fail-Kriterien**
* Die Benachrichtigung wird gar nicht oder mit erheblicher Verzögerung versendet.
* Die Benachrichtigung enthält fehlerhafte Informationen (z. B. falscher Status oder unvollständige Links).
* Die Benachrichtigungsfunktion belastet das System so stark, dass andere Prozesse beeinträchtigt werden.
* Mehrere Uploads eines Nutzers führen zu doppelten oder fehlenden Benachrichtigungen.

**Fallbacks**
* Manuelle Statusabfrage: Statt automatischer Benachrichtigungen wird der Uploadstatus auf einer Statusseite für den Nutzer abrufbar gemacht.
* Implementierung eines Zeitintervalls für Benachrichtigungen, um die Belastung des Systems zu reduzieren.
* Fehlerlogging: Falls Benachrichtigungen nicht zugestellt werden, wird der Fehler geloggt und der Nutzer kann über einen Support-Kanal benachrichtigt werden.

## Abbruch Funktion beim Upload
**Beschreibung**

Das Ziel ist die Implementierung einer Funktion, die es dem Nutzer erlaubt, den Upload einer oder mehrerer Dateien während des Uploadvorgangs abzubrechen. Zusätzlich soll der Nutzer nach dem Upload die Möglichkeit haben, ausgewählte Dateien aus dem System zu entfernen oder zu ändern, bevor diese weiterverarbeitet werden. Der Prototyp wird mit Testnutzern geprüft, um sicherzustellen, dass der Abbruch und die Nachbearbeitung zuverlässig funktionieren.

**Exit-Kriterien**
* Der Nutzer kann den Upload einzelner oder aller Dateien während des Prozesses abbrechen.
* Bereits hochgeladene Dateien können vom Nutzer verworfen oder geändert werden, bevor die Verarbeitung startet.
* Der Abbruch führt zu einer sauberen Entfernung der betroffenen Dateien aus dem System.
* Das System bleibt trotz Abbruch reaktionsfähig und stabil.

**Fail-Kriterien**
* Der Abbruch funktioniert nicht und der Upload wird trotz Abbruch fortgesetzt.
* Bereits hochgeladene Dateien lassen sich nicht mehr entfernen oder bearbeiten.
* Der Abbruch führt zu Fehlern in anderen laufenden Prozessen.
* Das System speichert abgebrochene Dateien dennoch im Hintergrund oder gibt irreführende Rückmeldungen.

**Fallbacks**
* Nachträgliche Bearbeitungsmöglichkeit: Falls ein direkter Abbruch nicht möglich ist, können Nutzer nach Abschluss des Uploads unerwünschte Dateien markieren und löschen.
* Pausierfunktion: Einführung einer Pause-Option, bei der der Uploadprozess gestoppt und der Nutzer über die weitere Fortsetzung entscheiden kann.
* Aufschiebung der Verarbeitung: Dateien werden zunächst in einem temporären Zustand gespeichert, bis der Nutzer ihre Verarbeitung explizit bestätigt.

## Überprüfung des Dateiformats
**Beschreibung**

Das Ziel ist die Implementierung einer Funktion, die hochgeladene Dateien vor der Verarbeitung auf ihr Dateiformat überprüft. Nur unterstützte Formate wie Bilder, Videos und Audiodateien sollen akzeptiert werden, während andere Formate wie PDFs, Textdateien oder unbekannte Formate abgelehnt werden. Dadurch wird verhindert, dass das System versucht, nicht kompatible Dateien zu komprimieren. Der Prototyp wird erstellt, um sicherzustellen, dass die Überprüfung zuverlässig funktioniert und unzulässige Dateiformate korrekt erkannt und abgelehnt werden.

**Exit-Kriterien**
* Das System erkennt unterstützte Dateiformate korrekt und lässt diese zu.
* Nicht unterstützte Formate werden zuverlässig abgelehnt, und der Nutzer erhält eine verständliche Fehlermeldung.
* Die Dateiformatprüfung erfolgt schnell und hat keinen spürbaren Einfluss auf die Uploadgeschwindigkeit.
* Es kommt zu keinem Versuch, unzulässige Dateien zu verarbeiten.

**Fail-Kriterien**
* Das System erkennt unterstützte Formate nicht und lehnt sie fälschlicherweise ab.
* Nicht unterstützte Formate werden fälschlicherweise akzeptiert und führen zu Fehlern bei der Verarbeitung.
* Die Überprüfung verlangsamt den Uploadprozess spürbar.
* Die Fehlermeldungen sind ungenau oder verwirrend, sodass der Nutzer nicht weiß, warum seine Datei abgelehnt wurde.

**Fallbacks**
* Anstelle einer detaillierten Formatprüfung wird eine einfache Whitelist verwendet, die nur bekannte und getestete Dateiformate akzeptiert.
* Manuelle Kontrolle: In einer Übergangsphase können unklare Dateiformate manuell vom Administrator geprüft werden, bevor sie verarbeitet werden.
* Vordefinierte Umleitung: Nicht unterstützte Dateien werden automatisch in einen separaten Ordner verschoben, mit einer Benachrichtigung an den Nutzer.
* Fehlerlog für Entwickler: Nicht unterstützte Formate werden geloggt, um die Liste der akzeptierten Formate bei Bedarf anzupassen und weiterzuentwickeln.