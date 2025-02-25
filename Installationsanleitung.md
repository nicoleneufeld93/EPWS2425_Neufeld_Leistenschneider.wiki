Benötigt werden folgende Extensions für VSC:
*  Maven for Java 
*  Extension Pack for Java
*  Debugger for Java

Außerdem muss Maven lokal auf dem Rechner installiert werden. 
Hierzu Maven unter [Maven](https://maven.apache.org/download.cgi) herunterladen, entpacken und in den 
Systemeigenschaften - Umgebungsvariablen - Path eine neue hinzufügen und den Pfad zur apache-maven\bin hinzufügen. 
Wir haben die Apache Maven unter C:\Program Files\Apache\ abgelegt.

Dann wird im VSC Explorer noch die dateikomprimierung Maven installiert, um die Dependencies herunter zu laden.
Danach wird die Anwendung über die DateikomprimierungApplication.java mit Start Debugging mithilfe von Java gestartet.

Nachdem die Anwendung gestartet ist, sieht man das Dashboard, um einen User zu erstellen, unter **localhost:8080/dashboard.html**. Hier kann man sich einen User erzeugen und bekommt im Popup den Link, wo der User seine Bilder komprimieren kann.
Die Datenbank ist unter **localhost:8080/h2-console** erreichbar. Hier muss die URL auf jdbc:h2:mem:testdb eingestellt werden. Der User Name lautet sa und das Passwort lautet password.
Hier kann die Datenbank mit einem SELECT * FROM app_user eingesehen werden.
Die Komprimierung für den User erhält man über den Link. Der Link ist so aufgebaut, dass der Anfangsteil immer gleich ist: **localhost:8080/index.html?userId=** 
Am Ende wird die UserId Nummer angegeben, um auf die Seite zu kommen.