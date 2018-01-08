## Ins( )

```php
Ins($Conn, $Table, $Columns = array(), $Data = array(), $CompCallback = null, $CompParam = null, $FailCallback = null, $FailParam = null)
```

***

```php
Ins()
```
Function Name

***

```php
$Conn
```
`Connection:` Class of the [Connection](c_connection)

***

```php
$Table
```
`String:` Table name

***

```php
$Coloumns
```
`String Array:` Each coloumn as a string separated by commas

***

```php
$Data
```
`String Array:` Each data as a string separated by commas

NOTE : Data and Coloum values correspond in position.

***

```php
$CompCallback
```
`String:` Function name to be called on success

***

```php
$FailCallback
```
`String:` Function name to be called on failure