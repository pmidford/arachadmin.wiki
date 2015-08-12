This table may implement synonyms for terms.  It is currently unused.

The `synonym` table contains 0 rows.

Field | Type         | Null | Default | Extra
------|--------------|------|---------|----------------
id    | int          | NO   | NULL    | primary key, auto increments
term  | int          | YES  | NULL    | foreign key to `term` table
text  | varchar(512) | YES  | NULL    | 
