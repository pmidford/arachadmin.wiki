This table has rows that represent taxa that are needed for annotation but do not appear in the standard taxonomy (NCBI).  These taxa can be added separately in the curation web app.  They will be merged into set of terms during owl generation.  The assumption is that these taxa will eventually be represented in the standard taxonomy and can be removed from this table, while retaining the `generated_id` or `external_id` columns  as 'same as' synonyms.   As in other cases, these fields are likely deprecated by uidsets.

Note that the taxon should have a parent, which might be either here (use `parent`) or a term from the standard taxonomy (use `parent_term`).

The authority field should link to an electronic source for the name (e.g., World Catalog of Spiders).

The `taxon` table currently contains 3 rows.

Field        | Type         | Null | Default | Comments
-------------|--------------|------|---------|----------------
id           | int          | NO   | NULL    | primary key, auto increments
generated_id | varchar(512) | YES  | NULL    | 
author       | varchar(512) | YES  | NULL    | assigned as part of name
year         | varchar(512) | YES  | NULL    | assigned as part of name
name         | varchar(512) | YES  | NULL    | taxonomic name
parent       | int          | YES  | NULL    | foreign key to this table
external_id  | varchar(64)  | YES  | NULL    | digital identifier from source specified by `authority` column
authority    | int          | YES  | NULL    | foreign key to `authority` table
parent_term  | int          | YES  | NULL    | foreign key to `term` table
merged       | char(1)      | YES  | NULL    | boolean, true when merged - not used
merge_status | varchar(64)  | YES  | NULL    | description of merge - not used
uidset       | int(11)      | YES  | NULL    | foreign key to `uidset` table
