<h3>UserLogInMessage</h3>

Wird gesendet, sobald ein User sich eingelogged hat.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>Username</td>
<td>String</td>
<td>Username des Benutzers</td>
</tr>
<tr>
<td>Password</td>
<td>String</td>
<td>Passwort des Benutzers</td>
</tr>
<tr>
<td>Email</td>
<td>String</td>
<td>E-mail Adresse des Benutzers</td>
</tr>
</table>

<br>

<h3>UserDisconnectedMessage</h3>

Wird gesendet, sobald ein User sich disconnected.

<br>

<h3>UserTimeoutMessage</h3>

Wird gesendet, sobald ein Timeout erfolgt.

<br>

<h3>UserRegisterMessage</h3>

Wird gesendet, sobald ein User sich registriert hat.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>Username</td>
<td>String</td>
<td>Username des Benutzers</td>
</tr>
<tr>
<td>Password</td>
<td>String</td>
<td>Passwort des Benutzers</td>
</tr>
<tr>
<td>Email</td>
<td>String</td>
<td>E-mail Adresse des Benutzers</td>
</tr>
</table>

<br>

<h3>UserLogoutMessage</h3>

Wird gesendet, sobald ein User sich ausgelogged hat.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>Username</td>
<td>String</td>
<td>Username des Benutzers</td>
</tr>
<tr>
<td>Password</td>
<td>String</td>
<td>Passwort des Benutzers</td>
</tr>
<tr>
<td>Email</td>
<td>String</td>
<td>E-mail Adresse des Benutzers</td>
</tr>
</table>

<br>

<h3>GameEvent</h3>

Wird gesendet, sobald eine Spielaktion erfolgt.

<table>
<tr>
<th>Eigenschaft</th>
<th>Datentyp</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>Game_ID</td>
<td>Long</td>
<td>ID des Spiels</td>
</tr>
<tr>
<td>Player_ID</td>
<td>String</td>
<td>ID des Spielers</td>
</tr>
</table>

<br>

<h3>PlayerCreatedMessage</h3>

Wird gesendet, sobald ein User einen Player erstellt hat.