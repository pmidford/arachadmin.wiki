This table specifies any special processing that is required to load an ontology from its uri.  There are currently three types of processing that might be specified - loading an owl ontology, loading a OBO format ontology, or loading NCBI taxonomy.  Currently processing NCBI taxonomy is no different from any OWL file except for some post-load filtering of non-arachnid taxa.  Since there are no OBO files being loaded, nor is NCBI being loaded directly from NCBI 'pipe-delimited' files, this table may be deprecated.

The `ontology_processing` table currently has 3 rows.

Field     | Type         | Null | Default | Comments
----------|--------------|------|---------|----------------
id        | int(11)      | NO   | NULL    | primary key, auto increments 
type_name | varchar(512) | YES  | NULL    |
