# Summary

For those who need to get reporting of their system this trait will give you the information required.

# Method Reference

### reportDatabaseStructure(void)
This report will initiate `\Kodols\MySQL\Report\Database\Structure` that is designed to calculate the size of your database and tables.

Report response example:
```
{
  "database" : {
    "size" : {
      "bytes" : "98304",
      "mb" : "0.09"
    },
    "rows" : "10",
    "name" : "my_database"
  },
  "tables" : [
    {
      "size" : {
        "bytes" : "98304",
        "mb" : "0.09"
      },
      "rows" : "10",
      "name" : "my_table",
      "created" : "1484817943"
    }
  ]
}
```

The query used to generate this report:
````
SELECT
  `ist`.`DATA_LENGTH`,
  `ist`.`INDEX_LENGTH`,
  `ist`.`TABLE_ROWS`,
  `ist`.`TABLE_NAME`,
  `ist`.`CREATE_TIME`
FROM
  `information_schema`.`TABLES` AS `ist`
WHERE
  `TABLE_SCHEMA` = "my_database"
```