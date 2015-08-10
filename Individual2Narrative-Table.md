This table implements a many-to-many relation between individuals and narratives.

The `individual2narrative` table contains 5 rows.

| Field      | Type    | Null | Key | Default | Extra          |
+------------+---------+------+-----+---------+----------------+
| id         | int(11) | NO   | PRI | NULL    | auto_increment |
| individual | int(11) | YES  | MUL | NULL    |                |
| narrative  | int(11) | YES  | MUL | NULL    |                |
