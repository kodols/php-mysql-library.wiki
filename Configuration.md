# Summary

Manages the connection information

# Method Reference

### setPort($value)
> `$value` integer value for the connection port

If not provided, this will default to `3306`

### getPort(void)

Returns the connection port value

### setHostname($value)
> `$value` string value for the connection hostname

If not provided, this will default to `localhost`

### getHostname(void)

Returns the connection hostname value

### setUsername($value)
> `$value` string value for the connection username

If not provided, this will default to `root`

### getUsername(void)

Returns the connection username value

### setPassword($value)
> `$value` string value for the connection password

If not provided, this will default to empty string

### getPassword(void)

Returns the connection password value

### setDatabase($value)
> `$value` string value for the database to select

If not provided, this will default to empty string

### getDatabase(void)

Returns the connection database value

### setTimeout($value)
> `$value` integer value for the timeout of the connection

If not provided, this will default to `30`
The connection timeout is handled code side. Every time a query is being executed the Server object will verify that the connection is within timeout range, if it has passed the range the active connection (even if still valid) will be dropped and a new (fresh) connection will be established. 

Reason we do it this way is, when using this library in a socket environment, the MySQL server will go away after its timeout has been reached. 

### getTimeout(void)

Returns the timeout value

### setPersistent($value)
> `$value` boolean value for the connection option to be persistent

If not provided, this will default to `FALSE`

### getPersistent(void)

Returns the option persistent value

### setEncoding($value)
> `$value` string value for the connection option of encoding

If not provided, this will default to `utf8`

### getEncoding(void)

Returns the option encoding value

### setLog($value)
> `$value` boolean value for the query logger to be active or not

If not provided, this will default to `TRUE`

### getLog(void)

Returns the query loger state value
