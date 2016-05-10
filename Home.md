Welcome to the Hockey-demo wiki!

Ich habe für Sie schnell eine Beispielapplikation geschrieben, die meine Fähigkeiten Ihnen demonstieren soll. Es ist eine Eishockey-Applikation, bei der ich die nordamerikanische Liga NHL nachbaue. Sie hat ein Admin-Bereich zur Einpflegung der Daten und ein Frontendbereich für Endnutzerkonsumierung. 

Die ganze Applikation ist auf Basis von JEE Techonologien gebaut. Als Persistenzschicht benutze ich JPA mit Hibernate als Provider. Alle Datenbankanfragen vom Admin und Frontend werden mithilfe der EJBs abgewickelt. Im Admin und im Frontend kommen JSF bzw. Spring MVC zum Einsatz.

## Installation
Als Allererstes bitte die Datenbank aufsetzen. Der SQL-Skript ist eingecheckt und befindet sich in der sql/data.sql-Datei. Die DataSource auf dem Server enthält folgende Connection URL: jdbc:sqlserver://localhost:1433;DatabaseName=Hockey;. Bitte sicherstellen, dass die Datenbank unter der angegebenen URL zu finden ist oder die URL anpassen. Bitte den Benutzer und das Passwort auch anpassen.

Der Wildfly-Server ist ebenfalls eingecheckt. An ihm müssen keine Anpassungen vorgenommen werden. Sie können sich jedoch das ear File selbst bauen und auf den Server deployen. Das sollte funktionieren.

Bei Fragen oder Anregungen können Sie sich jederzeit an mich wenden.