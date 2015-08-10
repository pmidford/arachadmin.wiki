claim table has 40 rows

Field | Type | Null | Default | Comments
----------------------|--------------|-----|---------|----------------
id                   | int      | NO   | NULL    | primary key, auto increments
publication          | int      | YES  | NULL    | foreign key to `publication`
behavior_term        | int      | NO   | NULL    | foreign key to `term` - no constraint?
evidence             | int      | YES  | NULL    | foreign key to `evidence_code` - needs review
primary_participant  | int      | YES  | NULL    | foreign key to `participant` - probably obsolete
generated_id         | varchar(512) | YES  | NULL    |
publication_behavior | varchar(512) | YES  | NULL    |
narrative            | int      | YES  | NULL    | foreign key to `narrative`
uidset               | int      | YES  | NULL    | foreign key to `uidset`
