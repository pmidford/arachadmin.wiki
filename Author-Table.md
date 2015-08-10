This table is a very basic implementation of author names.  It isn't currently used in the owl backend or web pages, but provides a way to hold and merge name variants of an author (c.f., `author_merge`)

The `author` table currently has 875 entries.

Field | Type | Allows Null | Default | Comment
------|------|------|-----|--------
id | int | NO | NULL | primary key, auto increments 
last_name | varchar(63)  | YES  | NULL    |                
given_names  | varchar(63)  | YES  | NULL    |                
assigned_id  | varchar(512) | YES  | NULL    |                
generated_id | varchar(512) | YES  | NULL    |                
merge_set    | int      | YES  | NULL    |foreign key to `merge_set`
