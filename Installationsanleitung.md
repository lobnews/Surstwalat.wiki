
Installationsanleitung:

Leider sehr sporadisch, da die Aufgabe von Marcel Scholz (ebenfalls KI-Modul (nicht) gemacht) kommentarlos nicht erfüllt wurde, obwohl er diese Aufgabe übernehmen wollte, während die anderen an der Server-Client Kommunikation gearbeitet haben.

Einrichtung in Eclipse:
EAR:
•	Neues EAR Projekt
•	Ear Verzeichnis auswählen
•	Als Name den Ordnernamen

Common:
•	Neues Java-Projekt
•	Common Verzeichnis auswählen
•	Als Name den Ordner Namen
•	Glassfish Libs zum Buildpath hinzufügen (appserv -> liegt in glassfish/lib)

EJB (für alle außer KI – da nicht funktionsfähig):
•	Neues EJB Projekt
•	EJB-Verzeichnis auswählen
•	Als Name den Ordnernamen
•	Zu Ear hinzufügen (im Dropdown)
•	Auf Letzter Seite alle Haken entfernen (Client zur Bean automatisch erzeugen deaktivieren)
•	Common zum Build-Path hinzufügen

Client:
•	Neues Java-Projekt
•	Client-Verzeichnis auswählen
•	Als Namen den Ordnernamen
•	Common in Build-Path hinzufügen
•	Libs hinzufügen (snakeyaml-1.23.jar aus FortDay/libs und erneut appserv aus Glassfish-libs)
 
Glassfish:
•	Ganz normal einrichten
•	Starten
•	Ear deployen