This table defines a vocabulary for domains of knowledge that an ontology might apply to.  For example, behavior, anatomy, chemical compounds, etc.  This is primarily used by the arachadmin web app to constrain the set of terms displayed when a choice is required.  For example, every claim has a behavior process term and the term drop down should only display terms that are behavior processes.  Currently implementation of this filtering is somewhat limited.
 
The `domain` table has 13 rows.

Field | Type         | Null | Default | Extra
------|--------------|------|-----|-------------------------
id    | int          | NO   | NULL    | primary key, auto increments
name  | varchar(512) | YES  | NULL    |
