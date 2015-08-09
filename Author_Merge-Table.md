This table implements a many-to-one relation among author names.  If multiple names have been merged by a curator, the row for each name in `authors` will reference a row in this table which points back to the row containing the 'preferred' form of the author's name.

The table `author_merge` currently has 0 rows.  There is a tool for populating it, but it needs further testing.

Field     | Type    | Null | Key | Default | Extra          
------------|---------|------|-----|---------|----------------
id        | int(11) | NO   | PRI | NULL    | auto_increment 
preferred | int(11) | YES  | MUL | NULL    |                

This page updated 9 August 2015