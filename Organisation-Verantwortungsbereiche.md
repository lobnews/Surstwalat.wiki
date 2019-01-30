**Verantwortungsbereiche**

**Metabereiche**
* GUI
* Dokumentation
* Präsentation

**Verantwortungsbereiche**

1. Usermanagement
1. Usersession
1. Locationmanagement
1. Itemmanagement
1. Healthmanagement
1. GlobalEventManagement
1. Matchmaking / Lobbymanagement
1. Dispatcher
1. KI

|1 - Usermanagement Stephan(ExaShox)|
|-|
|**Aufgaben**|
|Verwaltet User serverseitig und persistiert User-Objekte und deren nicht spielbezogene Daten.|
|**Ausgehende Ereignisse**|
|User loggt sich ein|
|User loggt sich aus|
|**Eingehende Ereignisse**|
|-|

|2 - Usersession Daniel|
|-|
|**Aufgaben**|
|Verwaltet Session-spezifische Daten. Verwaltet das Userinventar.|
|**Ausgehende Ereignisse**|
|-|
|**Eingehende Ereignisse**|
|[Userinteraktion]|

|3 - Locationmanagement Pascal|
|-|
|**Aufgaben**|
|Verwaltet das Spielbrett und dessen Felder. Speichert die Positionen aller Spielfiguren, Items und der Zone. Stellt Funktionen bereit um Positionen auszulesen.|
|**Ausgehende Ereignisse**|
|Item landet auf Feld|
|Spielfigur bewegt sich zu Feld|
|Spielfigur findet Item|
|Spielfigur x schlägt Spielfigur y|
|Zone schadet Spielfigur|
|**Eingehende Ereignisse**|
|Spielfigur bewegt sich (Richtung, Schritte)|
|Airdrop|

|4 - Itemmanagement Marvin|
|-|
|**Aufgaben**|
|Verwaltet und speichert Items. Stellt Funktionen bereit, um zufällige Items zu erhalten.|
|**Ausgehende Ereignisse**|
|-|
|**Eingehende Ereignisse**|
|-|

|5 - Healthmanagement Lars(lobnews)|
|-|
|**Aufgaben**|
|Verwaltet die Gesundheitswerte aller Spielfiguren|
|**Ausgehende Ereignisse**|
|Spielfigur verliert Gesundheit|
|Spielfigur stirbt|
|**Eingehende Ereignisse**|
|Zone schadet Spielfigur|
|Spielfigur x schlägt Spielfigur y|

|6 - GlobalEventManagement Rebekka|
|-|
|**Aufgaben**|
|Auslösen von globalen Ereignissen wie Airdrops, Zonenbewegung bzw. Vergrößerung. Nutzt Itemmanagement und Locationmanagement.|
|**Ausgehende Ereignisse**|
|Airdrop|
|Zone bewegt sich (Richtung, Felder)|
|**Eingehende Ereignisse**|
|Runde beginnt|
|Runde beendet|

|7 - Matchmaking / Lobbymanagement Niklas|
|-|
|**Aufgaben**|
|Kümmert sich um die Verwaltung von Spielsessions. Ordnet User (ggf. manuell ausgelöst) einem offenen Spiel zu und sperrt bei Spielstart den Beitritt.|
|**Ausgehende Ereignisse**|
|Spiel beginnt|
|User tritt Spiel bei|
|Spiel wurde erstellt|
|User verlässt Lobby|
|**Eingehende Ereignisse**|
|User möchte beitreten|
|User geht offline|

|8 - Dispatcher Johannes|
|-|
|**Aufgaben**|
|Übernimmt die Verwaltung des Spielablaufs. Bestimmt welcher Spieler an der Reihe ist und gibt die möglichen Aktionen des Spielers vor.|
|**Ausgehende Ereignisse**|
|Spieler x ist an der Reihe|
|Spieler x hat folgende Aktionen zur Verfügung|
|**Eingehende Ereignisse**|
|Spieler führt Aktion aus (Legt Bewegungsrichtung fest, würfelt, benutzt Item)|

|9 – KI Marcel|
|-|
|**Aufgaben**|
|Übernimmt die Verwaltung der Ki's. Bestimmt welche Aktionen die Kis ausführen.|
|**Ausgehende Ereignisse**|
|-|
|**Eingehende Ereignisse**|
||