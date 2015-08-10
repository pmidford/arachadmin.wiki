The `participant` currently has 48 rows.

| Field                  | Type         | Null | Default | Comment
+------------------------+--------------|------|---------|-------------------------
| id                     | int(11)      | NO   | NULL    | primary key, auto increments
| taxon                  | int(11)      | YES  | NULL    | foreign key to `term`
| substrate              | int(11)      | YES  | NULL    | foreign key to `term`
| anatomy                | int(11)      | YES  | NULL    | foreign key to `term`
| quantification         | varchar(16)  | YES  | NULL    | class/individual expression type
| generated_id           | varchar(512) | YES  | NULL    | may be obsolete
| publication_taxon      | varchar(512) | YES  | NULL    | taxon as appears in publication
| label                  | varchar(512) | YES  | NULL    | 
| publication_anatomy    | varchar(512) | YES  | NULL    | anatomy as it appears in publication
| publication_substrate  | varchar(512) | YES  | NULL    | substrate as it appears in publication
| publication_text       | varchar(512) | YES  | NULL    | source text from publication
| participation_property | int(11)      | YES  | NULL    | foreign key to `property`; relationship property to claim
| head_element           | int(11)      | YES  | NULL    | foreign key to `participant_element`; main element (links to claim)
| uidset                 | int(11)      | YES  | NULL    | foreign key to `uidset`
