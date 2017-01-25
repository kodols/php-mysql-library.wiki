# Summary

The library's main object connecting query builder, logging and native PDO functions.

# Method Reference

### __construct($configuration)
> `$configuration` contains the `\Kodols\MySQL\Configuration` object

### getNativePdo(void)

Returns native PHP PDO object.

### getConfiguration(void)

Returns attached `\Kodols\MySQL\Configuration` object

### build($format)
> `$format` a string identifier for query builder, possible values `insert`, `replace`, `ignore`, `select`, `update` or `delete`.

Returns the selected query builder

### isLogEnabled(void)
Returns boolean to identify if this server object is logging any queries registered against it.

### logQuery($format, $query)
> `$format` identifier / method name / query builder
>
> `$query` content of the log

Appends entry to the query log

### getQueryLog(void)
Returns the full query log of the server object **(Note that each server object has its own query log)**
