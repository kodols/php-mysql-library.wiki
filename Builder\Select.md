# Summary

Provides the SELECT query builder functionality. Each of the query builder instances is unique and they do not reference each other, so making nested queries is not an issue. 

# Method Reference

### reset(void)
Returns an empty build instance

### distinct()
Adds the DISTINCT type to query

### raw_column($name, $alias)
> `$name` column name that will not be formatted
>
> `$alias` an optional string to set columns alias

Usage case `SELECT count(0) as cnt FROM table` where `count(0)` would be `$name` and `cnt` would be `$alias`.

### column($name, $alias)
> `$name` column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$alias` an optional string to set columns alias

### column_reset(void)
Clears any input in column or raw_column

### subquery($query, $alias)
> `$query` this variable can have 2 options, either you provide a raw SQL query that will not be tempered with in any way, or you can provide a SELECT query builder instance that has not been executed, see [Builder Example](https://github.com/kodols/PHP-MySQL-Library/blob/master/demo/usage-query-builder.php) demo file.
>
> `$alias` an optional string to set subquery alias

### from($name, $alias)
> `$name` table name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$alias` an optional string to set table alias

You can call `from()` multiple times as it will add multiple from targets

### join($table, $alias, $format)
> `$table` table name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$alias` an optional string to set table alias
>
> `$format` an optional string to set join type. Default value is 'LEFT', if a non type JOIN was required an empty string should be provided.

### on($field1, $operator, $field2, $format)
> `$field1` column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$operator` connecting operator, in most cases '='
>
> `$field2` column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$format` optional string value, default 'AND', when calling `ON` multiple times a format separator must be provided AND/OR etc.

This method will relate to last called `join()`, if a new `join()` is called any `on()` called after that would refer to latest `join()`. If more than one `on()` is called within a `join()` you might need to alter the `$format`. Example would be: `LEFT JOIN table b ON a.id = b.id AND b.name = a.name`.

### where($field, $operator, $value, $format, $values2, $splitter)
> `$field` column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$operator` connecting operator, in most cases '='
>
> `$value` string value that will be treated as user input
>
> `$format` optional string value, format added after value
>
> `$values2` optional string value that will be treated as user input
>
> `$splitter` optional string value with default value of 'AND', used for separating where statements with `AND` or `OR`.

Generally you would use `where('a.user','=','b.user')` which would generate `a.user = b.user` but you can also dig deeper and use the format and values2 to create statements like `where('a.created','BETWEEN',$ts1,'AND',$ts2)`.

For more information see [Builder Example](https://github.com/kodols/PHP-MySQL-Library/blob/master/demo/usage-query-builder.php) demo file.

### or_where($field, $operator, $value, $format, $values2)
This is an alias function of `where` with pre selected `OR` separation from previous where statement

### and_where($field, $operator, $value, $format, $values2)
This is an alias function of `where` with pre selected `AND` separation from previous where statement

### raw_where($field, $operator, $value, $format, $values2, $splitter)
This is a replica of where function with the exception that `$value` and `$values2` would not be formatted.

### raw_or_where($field, $operator, $value, $format, $values2)
This is an alias function of `raw_where` with pre selected `OR` separation from previous where statement

### raw_and_where($field, $operator, $value, $format, $values2)
This is an alias function of `raw_where` with pre selected `AND` separation from previous where statement

### open(void)
Opens a new bracket level in `WHERE` statement separating itself from previous with `AND` statement

### or_open(void)
Opens a new bracket level in `WHERE` statement separating itself from previous with `OR` statement

### close(void)
Closes a bracket level in `WHERE` statement

### where_in_values($field, $values, $splitter, $prefix)
> `$field` column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$values` array with search values.
>
> `$splitter` optional string value with default value of 'AND' that would be the separator between this and previous where statement.
>
> `$prefix` optional string value that would be prefixed before the statement, if a search for `NOT IN` was done then a prefix of `NOT` would be required.

### or_where_in_values($field, $values)
This is an alias function of `where_in_values` with pre selected `OR` separation from previous where statement

### and_where_in_values($field, $values)
This is an alias function of `where_in_values` with pre selected `AND` separation from previous where statement

### where_not_in_values($field, $values, $splitter)
This is an alias function of `where_in_values` with pre selected `NOT` as the `$prefix`.

### or_where_not_in_values($field, $values)
This is an alias function of `where_in_values` with pre selected `NOT` as the `$prefix` and pre selected  `OR` separation from previous where statement.

### and_where_not_in_values($field, $values)
This is an alias function of `where_in_values` with pre selected `NOT` as the `$prefix` and pre selected  `AND` separation from previous where statement.

### where_in_subquery($field, $value, $splitter = 'AND', $prefix = '')
> `$field` column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$value` this variable can have 2 options, either you provide a raw SQL query that will not be tempered with in any way, or you can provide a SELECT query builder instance that has not been executed, see [Builder Example](https://github.com/kodols/PHP-MySQL-Library/blob/master/demo/usage-query-builder.php) demo file.
>
> `$splitter` optional string value with default value of 'AND' that would be the separator between this and previous where statement.
>
> `$prefix` optional string value that would be prefixed before the statement, if a search for `NOT IN` was done then a prefix of `NOT` would be required.

### and_where_in_subquery($field, $values)
This is an alias function of `where_in_subquery` with pre selected `AND` separation from previous where statement

### or_where_in_subquery($field, $values)
This is an alias function of `where_in_subquery` with pre selected `OR` separation from previous where statement

### where_not_in_subquery($field, $values, $splitter)
This is an alias function of `where_in_subquery` with pre selected `NOT` as the `$prefix`.

### and_where_not_in_subquery($field, $values)
This is an alias function of `where_in_subquery` with pre selected `NOT` as the `$prefix` and pre selected  `AND` separation from previous where statement.

### or_where_not_in_subquery($field, $values)
This is an alias function of `where_in_subquery` with pre selected `NOT` as the `$prefix` and pre selected  `OR` separation from previous where statement.

### group_by($column)
> `$column` string column name. This variable can contain `.` separator, this will be correctly formatted.

You may add as many group by columns you need.

### order_by($column, $direction)
> `$column` string column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$direction` string enum of `ASC` or `DESC`

You may add as many order by columns you need.

### offset($offset)
> `$offset` integer to set the result offset

### limit($limit)
> `$limit` integer to set the result limit
