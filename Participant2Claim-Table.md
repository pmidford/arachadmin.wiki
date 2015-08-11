This table implements a one-to-many relation between claims and participants.  It also specifies the OBO property (usually a form of `has_participant`) that connects the behavior in the claim and the class or individual expression specified by the participant's graph.
 
The `participant2claim` table currently contains 48 rows.

Field       | Type    | Null | Default | Comment
------------|---------|------|---------|----------------
id          | int     | NO   | NULL    | primary key, auto increments 
claim       | int     | YES  | NULL    | foreign key to `claim` table (missing constraint?)
participant | int     | YES  | NULL    | foreign key to `participant` table
property    | int     | YES  | NULL    | foreign key to `property` table
