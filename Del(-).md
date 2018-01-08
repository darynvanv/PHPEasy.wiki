## Del( )

```php
Del($Conn, $Table, $Where = array(), $CompCallback = null, $FailCallback = null)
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
$Where
```
`String Array:` Each WHERE as a string separated by commas with values
E.g : 
```php
"`id` = '1'"
```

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