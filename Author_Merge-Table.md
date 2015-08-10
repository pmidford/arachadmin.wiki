This table implements a many-to-one relation among author names.  If multiple names have been merged by a curator, the row for each name in `authors` will reference a row in this table which points back to the row containing the 'preferred' form of the author's name.

The table `author_merge` currently has 0 rows.  There is a tool within the arachadmin web app for populating it, but it needs further testing.

Field     | Type    | Null | Default | Comment         
------------|---------|------|-----|--------------
id        | int | NO   | NULL    | primary key, auto increments 
preferred | int | YES  | NULL    | foreign key to `author_table`

