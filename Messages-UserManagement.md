# UserManagementPersistBean 
### Register
|Bezeichnung |Datentyp |Beschreibung                |
|-           |-        |-                           |
|account     |Account  |Zusammen gesetzter Account  |
##### With
*  accountName
*  email
*  password

### Login
|Bezeichnung |Datentyp |Beschreibung                |
|-           |-        |-                           |
|account     |Account  |Zusammen gesetzter Account  |
##### With
*  accountName
*  password

### ChangePassword
|Bezeichnung |Datentyp |Beschreibung                |
|-           |-        |-                           |
|account     |Account  |Eingeloggter Account        |
##### With
*  account datas
*  new password

### UpdateEmailAddress
|Bezeichnung |Datentyp |Beschreibung                |
|-           |-        |-                           |
|account     |Account  |Eingeloggter Account        |
##### With
*  account datas
*  new email address

### DeleteAccount
|Bezeichnung |Datentyp |Beschreibung                |
|-           |-        |-                           |
|account     |Account  |Eingeloggter Account        |
##### With
*  account datas

# UserManagementMessageBean 
Deprecated
### Register
|Bezeichnung |Datentyp     |Beschreibung                      |
|-           |-            |-                                 |
|message     |ObjectMessage|Mit account objekt s. persistBean |

### Login
|Bezeichnung |Datentyp     |Beschreibung                      |
|-           |-            |-                                 |
|message     |ObjectMessage|Mit account objekt s. persistBean |

### ChangePassword
|Bezeichnung |Datentyp     |Beschreibung                      |
|-           |-            |-                                 |
|message     |ObjectMessage|Mit account objekt s. persistBean |

### UpdateEmailAddress
|Bezeichnung |Datentyp     |Beschreibung                      |
|-           |-            |-                                 |
|message     |ObjectMessage|Mit account objekt s. persistBean |

### DeleteAccount
|Bezeichnung |Datentyp     |Beschreibung                      |
|-           |-            |-                                 |
|message     |ObjectMessage|Mit account objekt s. persistBean |