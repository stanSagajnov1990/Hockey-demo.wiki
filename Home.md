Welcome to the Hockey-demo wiki!

Ich habe für Sie schnell eine Beispielapplikation geschrieben, die meine Fähigkeiten Ihnen demonstieren soll. Es ist eine Eishockey-Applikation, bei der ich die nordamerikanische Liga NHL nachbaue. Sie hat ein Admin-Bereich zur Einpflegung der Daten und ein Frontendbereich für Endnutzerkonsumierung. 

Die ganze Applikation ist auf Basis von JEE Techonologien gebaut. Als Persistenzschicht benutze ich JPA mit Hibernate als Provider. Alle Datenbankanfragen vom Admin und Frontend werden mithilfe der EJBs abgewickelt. Im Admin und im Frontend kommen JSF bzw. Spring MVC zum Einsatz.

## Installation
Als Allererstes bitte die Datenbank aufsetzen. Der SQL-Skript ist eingecheckt und befindet sich in der sql/data.sql-Datei. Die DataSource auf dem Server enthält folgende Connection URL: jdbc:sqlserver://localhost:1433;DatabaseName=Hockey;. Bitte sicherstellen, dass die Datenbank unter der angegebenen URL zu finden ist oder die URL anpassen. Bitte den Benutzer und das Passwort auch anpassen.

Der Wildfly-Server ist ebenfalls eingecheckt. An ihm müssen keine Anpassungen vorgenommen werden. Sie können sich jedoch das ear File selbst bauen und auf den Server deployen. Das sollte funktionieren.

## Bedienung
Admin
Der Admin hat 4 Seiten, die man aufrufen kann. 
http://localhost:8080/Hockey-main/player_list.jsf
http://localhost:8080/Hockey-main/player_create.jsf
http://localhost:8080/Hockey-main/player_edit.jsf
http://localhost:8080/Hockey-main/game_create.jsf

Die ersten 3 Seiten ermöglichen das Erstellen, Editieren und Auflistung aller Spieler. 
Mit der letzten Seite kann man ein Spiel in die Datenbank eintragen. Eine Auflistung der Spiele im Frontend gibt es nocht nicht.

Frontend
http://localhost:8080/Hockey-web/player.htm?id=1
http://localhost:8080/Hockey-web/all_players.htm
Mit den beiden Seiten kann man die einzelnen Spieler ansehen und alle Spieler aufgelistet bekommen.
Mit der ersten Seite habe ich folgende Seite nachgemacht : https://www.nhl.com/player/alex-ovechkin-8471214



Bei Fragen oder Anregungen können Sie sich jederzeit an mich wenden.
Vielen Dank für die Mühe.