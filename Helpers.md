# Summary

In projects usually 80% of the time you have to use very basic inserts, updates and deletes, so to make life easier this helper trait should be very useful to our users.

# Method Reference

### insert($table, $values)
> `$table` a string referencing MySQL table name
>
> `$values` an array containing rows (column => insert value)

A generic `INSERT INTO $table (column1, column2, column3) VALUES(value1, value2, value3)` will be executed, then if successful insert a insert id will be returned.

### ignore($table, $values)
> `$table` a string referencing MySQL table name
>
> `$values` an array containing rows (column => insert value)

A generic `INSERT IGNORE INTO $table (column1, column2, column3) VALUES(value1, value2, value3)` will be executed, then if successful insert a insert id will be returned.

### replace($table, $values)
> `$table` a string referencing MySQL table name
>
> `$values` an array containing rows (column => insert value)

A generic `REPLACE INTO $table (column1, column2, column3) VALUES(value1, value2, value3)` will be executed, then if successful insert a insert id will be returned.

### update($table, $set, $where)
> `$table` a string referencing MySQL table name
>
> `$set` an array containing rows (column => insert value)
>
> `$where` an optional array containing rows (column => insert value)

A generic `UPDATE $table SET column1=value1, column2=value2 WHERE column3=value3 AND column4=value4` will be executed.

### delete($table, $where)
> `$table` a string referencing MySQL table name
>
> `$where` an optional array containing rows (column => insert value)

A generic `DELETE FROM $table WHERE column1=value1 AND column1=value1` will be executed.