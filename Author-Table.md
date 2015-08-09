This table is a very basic implementation of author names.  It isn't currently used in the owl backend or web pages, but provides a way to hold and merge name variants of an author (c.f., `author_merge`)

The `author` table currently has 875 entries.

Field | Type | Null | Key | Default | Extra
------|------|------|-----|---------|-------
id | int(11) | NO | PRI | NULL | auto_increment 
last_name | varchar(63)  | YES  |     | NULL    |                
given_names  | varchar(63)  | YES  |     | NULL    |                
assigned_id  | varchar(512) | YES  |     | NULL    |                
generated_id | varchar(512) | YES  |     | NULL    |                
merge_set    | int(11)      | YES  | MUL | NULL    |                

Last update 9 August 2015