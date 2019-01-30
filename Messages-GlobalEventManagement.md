<h3>UPDATE_ZONE</h3>

Wird am Anfang der Runde an Dispatcher, Client und Locationmanagement gesendet und beinhaltet die Größe der aktuellen und der nächsten sicheren Zone.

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
<td>CURRENT_ZONE_BEGIN</td>
<td>Integer</td>
<td>Start giftigen Zone</td>
</tr>
<tr>
<td>CURRENT_ZONE_SIZE</td>
<td>Integer</td>
<td>Größe der aktuell giftigen Zone</td>
</tr>
<tr>
<td>NEXT_ZONE_BEGIN</td>
<td>Integer</td>
<td>Start giftigen Zone</td>
</tr>
<tr>
<td>NEXT_ZONE_SIZE</td>
<td>Integer</td>
<td>Größe der nächsten giftigen Zone</td>
</tr>
</table>

<h3>TRIGGER_AIRDROP</h3>

Wird an das Itemmanagement gesendet um zu signalisieren, dass ein Airdrop erfolgen soll.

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
</table>

<h3>TRIGGER_STARTING_ITEMS</h3>

Wird an das Itemmanagement gesendet um zu signalisieren, dass die Items zu Beginn des Spiels erstellt werden sollen.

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
</table>

<h3>TRIGGER_DAMAGE</h3>

Wird an das Healthmanagement gesendet um zu signalisieren, dass eine Figur Schaden erhalten soll.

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
<td>DAMAGE</td>
<td>Integer</td>
<td>Erhaltener Schaden</td>
</tr>
<tr>
<td>Body</td>
<td>List<Integer></td>
<td>Liste der IDs von betroffenen Token</td>
</tr>
</table>