**Spielregeln Fort Day**

***Spielziel***

Ziel des Spiels ist es, als letzter Spieler noch Figuren auf dem Spielfeld zu haben. Hierfür müssen die Spielfiguren der anderen Mitspieler vom Feld geschmissen werden, oder ihre HP müssen auf 0 fallen.

***Spielvorbereitung***

Zu Spielbeginn wird ein Startspieler ermittelt, dies geschieht per Zufall. Jeder Spieler hat 4 Spielfiguren, jede dieser Spielfiguren startet mit 10 HP und muss zunächst noch auf das Feld gesetzt werden. Hierfür werden zufällig die Spielfiguren auf dem Feld verteilt, bei der Verteilung kann es nicht dazu kommen, dass eine Spielfigur von einer anderen geschmissen wird.

***Spielzug***

```mermaid  
graph TD;
    Zugbeginn-->Schadensermittlung; 
    Schadensermittlung-->Inventar; 
    Schadensermittlung-->Wurf;
    Inventar-->Würfelauswahl;
    Würfelauswahl-->Wurf;
    Inventar-->Trankauswahl;
    Trankauswahl-->Figurenheilungsauswahl;
    Figurenheilungsauswahl-->Wurf;
    Wurf-->Figurenauswahl;
    Figurenauswahl-->Bewegung;  
    Bewegung-->Nichts;
    Bewegung-->Schmeißen; 
    Bewegung-->Item;
    Nichts-->Zugende;
    Schmeißen-->Zugende;
    Item-->Zugende;
```
Wenn ein Spieler am Zug ist, wird zuerst ermittelt, ob einer seiner Figuren Schaden erleidet. Dies ist der Fall, wenn sich eine Figur innerhalt der giftigen Zone befindet.
Der Spieler kann sich zunächst entscheiden, ob er für seinen Spielzug ein Item einsetzen möchte. Als Items hat er Medikamente oder spezielle Würfel zur Verfügung, es kann aber pro Runde nur ein Item eingesetzt werden. Nachdem der Spieler dann gegebenenfalls ein Item eingesetzt hat, findet der Wurf statt. Steht das Ergebnis fest wählt der Spieler eine Figur, mit der er ziehen möchte. Er kann keine Figur wählen, mit der er eine eigene Figur schlagen würde. Je nachdem wo die Spielfigur landet können verschiedene Ereignisse eintreten:
1.  Der Spieler landet auf einem freien Feld, nichts geschieht.
2.  Der Spieler landet auf einem Feld, auf dem bereits eine andere Figur steht, dann wird diese von dem Feld geschmissen und scheidet aus dem Spiel aus.
3.  Der Spieler landet auf einem Feld, auf dem ein Item liegt. Besagtes Item landet in seinem Inventar.

***Ereignisse***

*Zonenbewegung*

Es gibt auf dem Spielfeld eine giftige Zone, die sich alle 3 Runden vergrößert. Befindet eine Spielfigur sich zu Beginn des Spielerzuges innerhalb dieser Zone, dann erleidet sie Schaden. Der Schaden beträgt zunächst 1, erhöht sich aber sobald das Spielfeld vergrößert wird jeweils um 1.

*Itemdrop*

Sobald ein Spieler eine 6 erwürfelt landet an einer zufälligen, unbesetzten Position auf dem Spielfeld ein Item. Die Spieler wissen allerdings nicht, um welches Item es sich spezifisch handelt.

*Ausscheidung eines Spielers*

Wenn ein Spieler seine letzte Spielfigur verliert, dann werden die Items aus seinem Inventar zufällig auf das Spielfeld verteilt.

***Items***

Diese kann ein Spieler einsammeln, indem er seinen Zug auf einem Feld mit einem Item beendet. Items können zu Beginn des Spielzuges von einem Spieler über das Inventar ausgewählt werden, um sie zu benutzen. Es kann pro Spielzug nur ein Item genutzt werden und jedes genutzte Item verschwindet nach Gebrauch aus dem Inventar.

Es gibt zwei verschiedene Arten von Items:
1.  Medikamente
2.  Spezialwürfel

*Medikamente*

Medikamente heilen die HP eines Spielers um die angegebene Anzahl. Dabei gibt es folgende Stufen:
*  Level 1 Medikament: +2 HP
*  Level 2 Medikament: +4 HP
*  Level 3 Medikament: +6 HP
*  Level 4 Medikament: +8 HP

*Würfel*

Die speziellen Würfel sind dazu da, um bestimmte Würfelergebnisse wahrscheinlicher zu machen, oder bieten die Möglichkeit höhere Augenzahlen zu erzielen. Es gibt folgende Spezialwürfel:
*  Mini-Würfel: enthält die Zahlen 1-3
*  Midi-Würfel: enthält die Zahlen 3-6
*  Maxi-Würfel: enthält die Zahlen 7-12
*  1-er Würfel: enthält nur die Zahl 1
*  6-er Würfel: enthält nur die Zahl 6
*  gerader Würfel: enthält die Zahlen 2, 4 und 6
*  ungerader Würfel: enthält die Zahlen 1, 3 und 5
*  Partner Würfel: enthält die Zahlen 1-3, dafür darf eine zweite Figur um die gleiche Anzahl bewegt werden
*  Doppel Würfel: enthält die Zahlen 1-6, darf zwei Mal für eine Figur gewürfelt werden
*  rückwärts Würfel: enthält die Zahlen -1 bis -6 (die Spielfigur wird in die entgegengesetzte Richtung gezogen)