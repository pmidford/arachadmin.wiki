This table has a row for each ontology loaded into the web app.  It is also used to maintain a local cache of ontology files, which is used by the both the web app and the owl generator in case the web is unavailable (the web app can be, and currently is, run from a local server).

The `ontology_source` table has 13 rows.

Field       | Type         | Null | Default | Comment
------------|--------------|------|---------|----------------
id          | int(11)      | NO   | NULL    | primary key, auto increments
processing  | int(11)      | YES  | NULL    | foreign key to `ontology_processing`
last_update | datetime     | YES  | NULL    | timestamp to implement cache
domain      | int(11)      | YES  | NULL    | foreign key to `domain`
authority   | int(11)      | YES  | NULL    | foreign key to `authority`
name        | varchar(512) | YES  | NULL    | name of the ontology
source_url  | varchar(512) | YES  | NULL    | url where ontology can be loaded
