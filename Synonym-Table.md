This table may implement synonyms for terms.  It is currently unused.

The `synonym` table contains 0 rows.

| Field | Type         | Null | Key | Default | Extra          |
+-------+--------------+------+-----+---------+----------------+
| id    | int(11)      | NO   | PRI | NULL    | auto_increment |
| term  | int(11)      | YES  | MUL | NULL    |                |
| text  | varchar(512) | YES  |     | NULL    |                |
