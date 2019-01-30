**NoCollisionMessage**

Keine Kollisionen mehr vorhanden. 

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


**PLAYER_ON_FIELD**

Spielfigur auf einem Feld'.


<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>Player id</td>
</tr>
<tr>
<td>TOKEN_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
<tr>
<td>FIELD_ID</td>
<td>Integer</td>
<td>Die Nummer des Feldes</td>
</tr>
</table>

**COLLISION_WITH_PLAYER**

Kollision mit einem Gegner.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>Player id</td>
</tr>
<tr>
<td>TOKEN_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
<tr>
<td>ENEMY_PLAYER_ID</td>
<td>Integer</td>
<td>ID des Gegners</td>
</tr>
<tr>
<td>ENEMY_CHARACTER_ID</td>
<td>Integer</td>
<td>ID der Spielfigur des Gegeners</td>
</tr>
</table>

**COLLISION_WITH_ITEM**

Kollision mit einem Item.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>Player id</td>
</tr>
<tr>
<td>TOKEN_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
<tr>
<td>ITEM_ID</td>
<td>Integer</td>
<td>ID des Items</td>
</tr>
</table>

**TOKENS_IN_TOXIC**

Liste der Figuren die im Gift stehen.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des Spiels</td>
</tr>
<tr>
<td>Characters</td>
<td>List<Tokens></td>
<td>Liste der Token.</td>
</tr>
</table>

**COLLISION_WITH_OWN_CHARACTER**

Kollision mit einer eigenen Figur.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des Spiels</td>
</tr>
<tr>
<td>PLAYER_ID</td>
<td>Integer</td>
<td>Player id</td>
</tr>
<tr>
<td>TOKEN_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
</table>

**TOXIC_CHANGE**

Zone hat sich verändert.


<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>GAME_ID</td>
<td>Integer</td>
<td>ID des Spiels</td>
</tr>
</table>
