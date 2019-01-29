<h3>AssignPlayer</h3>

Wird gesendet, sobald ein Spieler einem Benutzer zugewiesen wurde.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.AssignPlayer (ordinal)</td>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>USER_ID</td>
<td>Integer</td>
<td>ID des Benutzers (-1 für KI)</td>
</tr>
<tr>
<td>Body</td>
<td>Integer</td>
<td>Die zugewiesene Spielernummer (1-4)</td>
</tr>
</table>

<br>
<h3>StartRound</h3>

Wird gesendet, wenn eine Runde beginnt.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.StartRound (ordinal)</td>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>DISPLAY_MESSAGE</td>
<td>String</td>
<td>Nachricht zum Anzeigen im Client ("Runde X")</td>
</tr>
<tr>
<td>Body</td>
<td>Integer</td>
<td>Die fortlaufende Nummer der neuen Runde</td>
</tr>
</table>

<br>
<h3>AssignActivePlayer</h3>

Wird gesendet, wenn ein Spieler an die Reihe gelangt.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.AssignActivePlayer (ordinal)</td>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>ID des Spielers</td>
</tr>
<tr>
<td>DISPLAY_MESSAGE</td>
<td>String</td>
<td>Nachricht zum Anzeigen im Client ("Spieler X ist an der Reihe")</td>
</tr>
<tr>
<td>Body</td>
<td>Integer</td>
<td>Nummer des Spielers (1-4)</td>
</tr>
</table>


<br>
<h3>PlayerRoll</h3>

Wird gesendet, sobald ein Spieler würfelt.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.PlayerRoll (ordinal)</td>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>DISPLAY_MESSAGE</td>
<td>String</td>
<td>Nachricht zum Anzeigen im Client ("Spieler X würfelt eine Y")</td>
</tr>
<tr>
<td>PLAYER_NO</td>
<td>Integer</td>
<td>Nummer des Spielers (1-4)</td>
</tr>
<tr>
<td>Body</td>
<td>Integer</td>
<td>Der gewürfelte Wert</td>
</tr>
</table>

<br>
<h3>EliminatePlayer</h3>

Wird gesendet, wenn ein Spieler aus dem Spiel ausscheidet.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.EliminatePlayer (ordinal)</td>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>ID des Spielers</td>
</tr>
<tr>
<td>DISPLAY_MESSAGE</td>
<td>String</td>
<td>Nachricht zum Anzeigen im Client ("Spieler X scheidet aus")</td>
</tr>
<tr>
<td>Body</td>
<td>Integer</td>
<td>Die Nummer des Spielers (1-4)</td>
</tr>
</table>