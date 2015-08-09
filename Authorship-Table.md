authorship has 0 rows.

Field       | Type    | Null | Key | Default | Extra
-------------|---------|------|-----|---------|----------------
id          | int(11) | NO   | PRI | NULL    | auto_increment
publication | int(11) | YES  | MUL | NULL    |
author      | int(11) | YES  | MUL | NULL    |
position    | int(11) | YES  |     | NULL    |
