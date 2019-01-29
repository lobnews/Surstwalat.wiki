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


**PlayerOnFieldMessage**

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
<td>CHARACTER_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
<tr>
<td>Field</td>
<td>Integer</td>
<td>Die Nummer des Feldes</td>
</tr>
</table>

**CollisionWithPlayerMessage**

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
<td>CHARACTER_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
<tr>
<td>ENEMYPLAYER_ID</td>
<td>Integer</td>
<td>ID des Gegners</td>
</tr>
<tr>
<td>ENEMY_CHARACTER_ID</td>
<td>Integer</td>
<td>ID der Spielfigur des Gegeners</td>
</tr>
</table>

**CollisionWithItemMessage**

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
<td>CHARACTER_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
<tr>
<td>ITEM_ID</td>
<td>Integer</td>
<td>ID des Items</td>
</tr>
</table>

**CharactersInToxicMessage**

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

**CollisionWithOwnCharacterMessage**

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
<td>CHARACTER_ID</td>
<td>Integer</td>
<td>ID der Spielfigur</td>
</tr>
</table>

**ToxicChangedMessage**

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
<tr>
<td>Fields</td>
<td>List<Integer></td>
<td>Liste der Felder die Gift sind</td>
</tr>
</table>
