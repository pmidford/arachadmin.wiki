authority table has 12 rows

Field  | Type         | Null | Key | Default | Extra
--------|--------------|------|-----|---------|----------------
id     | int(11)      | NO   | PRI | NULL    | auto_increment
domain | int(11)      | YES  | MUL | NULL    |
uri    | varchar(512) | YES  |     | NULL    |
name   | varchar(512) | YES  |     | NULL    |

