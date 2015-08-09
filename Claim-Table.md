claim table has 40 rows

Field | Type | Null | Key | Default | Extra
----------------------|--------------|------|-----|---------|----------------
id                   | int(11)      | NO   | PRI | NULL    | auto_increment
publication          | int(11)      | YES  | MUL | NULL    |
behavior_term        | int(11)      | NO   |     | NULL    |
evidence             | int(11)      | YES  |     | NULL    |
primary_participant  | int(11)      | YES  | MUL | NULL    |
generated_id         | varchar(512) | YES  |     | NULL    |
publication_behavior | varchar(512) | YES  |     | NULL    |
narrative            | int(11)      | YES  | MUL | NULL    |
uidset               | int(11)      | YES  | MUL | NULL    |
