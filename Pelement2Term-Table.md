This table provides a many-to-one mapping between participant_elements and terms (= class terms).

The `pelement2term` table current contains 66 rows.

Field   | Type | Null | Default | Comment
--------|------|------|---------|----------------
id      | int  | NO   | NULL    | primary key, auto increments
element | int  | YES  | NULL    | foreign key to `participant_element`
term    | int  | YES  | NULL    | foreign key to `term`
