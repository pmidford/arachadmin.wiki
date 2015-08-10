This table links a `author` row to a `publication` row, imposing an order, which would otherwise be lost, apart from the publication's raw `author_string` field. 

The `authorship` table has 0 rows.  It has been filled in previous versions, and a tool existing within the web app to generate it.

Field       | Type    | Null | Default | Extra
------------|---------|------|---------|----------------
id          | int(11) | NO   | NULL    | primary key, auto increments
publication | int(11) | YES  | NULL    | foreign key for `publication` table
author      | int(11) | YES  | NULL    | foreign key for `author` table
position    | int(11) | YES  | NULL    | where the author appears in the list of authors
