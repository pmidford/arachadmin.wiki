This table holds basic citation information for publications in the database.  Note that inclusion in the database does not, by itself reflect the status of any curation activity beyond having the citation information entered (see the [Publication Curation Table](https://github.com/pmidford/arachadmin/wiki/publication_curation-table)).

The `publication` table currently has 566 rows.

Field              | Type         | Null | Default | Comments
-------------------|--------------|-----------|---------|----------------
id                 | int          | NO   | NULL    | primary key; auto increments
publication_type   | varchar(31)  | YES  | NULL    | string identifying journal, chapter, etc.
dispensation       | varchar(31)  | YES  | NULL    | is the material available/acquired
downloaded         | date         | YES  | NULL    | date material acquired
reviewed           | date         | YES  | NULL    | initial curation
title              | longtext     | YES  | NULL    | 
alternate_title    | longtext     | YES  | NULL    | 
author_list        | longtext     | YES  | NULL    | author names, semicolon separated; secondary key on first 32 chars
editor_list        | longtext     | YES  | NULL    | editor names, same format
volume             | int          | YES  | NULL    | (should be varchar)
curation_status    | int          | YES  | NULL    | foreign key to `curation_status` table
curation_update    | datetime     | YES  | NULL    | date of last curation activity
doi                | varchar(512) | YES  | NULL    | source identifier if available, otherwise use generated_id
publication_year   | varchar(512) | YES  | NULL    | 
source_publication | varchar(512) | YES  | NULL    | name of publication
generated_id       | varchar(512) | YES  | NULL    | if doi is unavailable (should be obsolete)
publication_date   | varchar(512) | YES  | NULL    | 
issue              | varchar(512) | YES  | NULL    |
page_range         | varchar(512) | YES  | NULL    | 
serial_identifier  | varchar(512) | YES  | NULL    | additional misc identifying information, not often used
uidset             | int          | YES  | NULL    | foreign key to `uidset`
