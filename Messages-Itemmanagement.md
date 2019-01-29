**Itemmanagement**<br><br>

Ausgehende Nachricht:<br>

Ein Item dem Spielfeld hinzufügen, wenn nachrichtig gesendet wird.<br>
****ITEM_SPAWN****
<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>ITEM_ID</td>
<td>Integer</td>
<td>Item ID</td>
</tr>
<tr>
<td>ITEM_POS</td>
<td>Integer</td>
<td>Position des Items;<br>wenn -1 belibige freie Position</td>
</tr>
</table>
<br><br>

Player hebte Item auf
****ITEM_ADD_TO_USER****
<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>Player ID</td>
</tr>
<tr>
<td>ITEM_ID</td>
<td>Integer</td>
<td>Item ID</td>
</tr>
</table>
<br><br>

PLAYER_INVENTAR

Das Inventar eines Spielers für Client und KI<br>

wird nach Anfrage von SEND_PLAYER_INVENTAR mit PLAYER_NO rausgesendet

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des aktuellen Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>Player ID</td>
</tr>
<tr>
<td>im body</td>
<td>List<Item></td>
<td>Item ID</td>
</tr>
</table>
<br><br>

Das Inventar eines Spieler module auser KI<br>
DB