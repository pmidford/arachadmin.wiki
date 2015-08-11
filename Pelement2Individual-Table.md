This table provides a many-to-one mapping between participant_elements and individuals.

The `pelement2individual` table currently has 36 elements.

Field      | Type    | Null | Default | Comment
-----------|---------|------|---------|----------------
id         | int(11) | NO   | NULL    | primary key, auto increments
element    | int(11) | YES  | NULL    | foreign key to `participant_element`
individual | int(11) | YES  | NULL    | foreign key to `individual`
