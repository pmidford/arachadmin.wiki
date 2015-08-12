This table contains rows that represent unique ids for entries in several tables, and serves as the heart of the upgraded unique id system.  By moving all the ids to one table, uniqueness of uri's can be enforced.

The `uidset` table currently contains 132916 rows.

Field        | Type         | Null | Default | Comments
-------------|--------------|------|---------|----------------
id           | int          | NO   | NULL    | primary key, auto increments
source_id    | varchar(256) | YES  | NULL    | 
generated_id | varchar(64)  | YES  | NULL    | constrained unique
ref_id       | varchar(64)  | YES  | NULL    | constrained unique
