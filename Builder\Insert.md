# Summary

Provides the SELECT query builder functionality. Each of the query builder instances is unique and they do not reference each other, so making nested queries is not an issue. 

# Method Reference

### reset(void)
Returns an empty build instance

### into($name)
alias for `table` method

### table($name)
> `$name` table name. This variable can contain `.` separator, this will be correctly formatted.

### set($column, $value)
> `$column` column name. This variable can contain `.` separator, this will be correctly formatted.
>
> `$value` string value treated as user input

### value($value)
> `$value` string value treated as user input