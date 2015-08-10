This table identifies an authority for electronic resources (currently just obo ontologies and provides a contact uri and a name).  Contact uri allows use of the `mailto` protocol.
 
The `authority` table currently has 12 rows

Field  | Type         | Null | Default | Extra
--------|--------------|-----|---------|----------------
id     | int      | NO   | NULL    | primary key, auto_increments
domain | int      | YES  | NULL    | foreign key to `domain`
uri    | varchar(512) | YES | NULL    | uri link to person or group
name   | varchar(512) | YES | NULL    | name of person or group

