The `participant2claim` table currently contains 48 rows.

| Field       | Type    | Null | Key | Default | Extra          |
+-------------+---------+------+-----+---------+----------------+
| id          | int(11) | NO   | PRI | NULL    | auto_increment |
| claim       | int(11) | YES  |     | NULL    |                |
| participant | int(11) | YES  | MUL | NULL    |                |
| property    | int(11) | YES  | MUL | NULL    |                |
