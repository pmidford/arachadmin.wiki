This table has rows that represent edges in the graph defining a participant. 

The `participant_link` table currently has 48 rows.

Field    | Type | Null | Default | Comments
---------|------|------|---------|----------------
id       | int  | NO   | NULL    | primary key, auto increments
child    | int  | YES  | NULL    | foreign key to `participant_element`
parent   | int  | YES  | NULL    | foreign key to `participant_element`
property | int  | YES  | NULL    | foreign key to `property`
