This table contains rows that represent class terms loaded from source ontologies.

The `term` table contains 132245 rows.

Field        | Type         | Null | Default | Comments
-------------|--------------|------|---------|----------------
id           | int(11)      | NO   | NULL    | primary key, auto increments
domain       | int(11)      | YES  | NULL    | foreign key to `domain` table
authority    | int(11)      | YES  | NULL    | foreign key to `authority` table
comment      | varchar(512) | YES  | NULL    | rdf:comment from source ontology
generated_id | varchar(512) | YES  | NULL    | rarely used, likely deprecated by uidset
label        | varchar(512) | YES  | NULL    | rdf:label from source ontology
source_id    | varchar(512) | YES  | NULL    | URI from source ontology
uidset       | int(11)      | YES  | NULL    | foreign key to `uidset` table
