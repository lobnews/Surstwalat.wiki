<h3>SET_TOKEN_HEALTH</h3>

Setzt die Gesundheit des angegebenen Tokens auf den Wert.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.SET_TOKEN_HEALTH (ordinal)</td>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>TOKEN_ID</td>
<td>Integer</td>
<td>ID des Tokens</td>
</tr>
<tr>
<td>HEALTH</td>
<td>Integer</td>
<td>Die Gesundheit des Tokens</td>
</tr>
</table>

<h3>TOKEN_DEATH</h3>

Wird gesendet, wenn ein Token stirbt. Sollte es der letzte Token gewesen sein, wird ein PLAYER_DEATH gesendet.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.TOKEN_DEATH (ordinal)</td>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>TOKEN_ID</td>
<td>Integer</td>
<td>ID des Tokens</td>
</tr>
</table>

<h3>PLAYER_DEATH</h3>

Wird gesendet, wenn der letzte Token eines Spielers stirbt.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.PLAYER_DEATH (ordinal)</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>ID des "gestorbenen" Spielers</td>
</tr>
</table>

<h3>TOKEN_CREATED</h3>

Die Tokens wurden erstellt.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>MESSAGE_TYPE</td>
<td>Integer</td>
<td>MessageType.TOKEN_CREATED (ordinal)</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>ID des Spieler, für den die Tokens erstellt wurden</td>
</tr>
<tr>
<td>PLAYER_NO</td>
<td>Integer</td>
<td>Zugewiesene Nummer des Spielers (1-4)</td>
</tr>
<tr>
<td>BODY</td>
<td>LinkedList<Integer></td>
<td>Liste der Tokens</td>
</tr>
</table>