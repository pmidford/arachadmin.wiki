This table holds basic citation information for publications in the database.  Note that inclusion in the database does not, by itself reflect the status of any curation activity beyond having the citation information entered (see [https://github.com/pmidford/arachadmin/wiki/publication_curation-table](Publication Curation Table)

The `publication` table currently has 566 rows.

| Field              | Type         | Null | Key | Default | Extra          |
+--------------------+--------------+------+-----+---------+----------------+
| id                 | int(11)      | NO   | PRI | NULL    | auto_increment |
| publication_type   | varchar(31)  | YES  |     | NULL    |                |
| dispensation       | varchar(31)  | YES  |     | NULL    |                |
| downloaded         | date         | YES  |     | NULL    |                |
| reviewed           | date         | YES  |     | NULL    |                |
| title              | longtext     | YES  |     | NULL    |                |
| alternate_title    | longtext     | YES  |     | NULL    |                |
| author_list        | longtext     | YES  | MUL | NULL    |                |
| editor_list        | longtext     | YES  |     | NULL    |                |
| volume             | int(11)      | YES  |     | NULL    |                |
| curation_status    | int(11)      | YES  | MUL | NULL    |                |
| curation_update    | datetime     | YES  |     | NULL    |                |
| doi                | varchar(512) | YES  |     | NULL    |                |
| publication_year   | varchar(512) | YES  |     | NULL    |                |
| source_publication | varchar(512) | YES  |     | NULL    |                |
| generated_id       | varchar(512) | YES  |     | NULL    |                |
| publication_date   | varchar(512) | YES  |     | NULL    |                |
| issue              | varchar(512) | YES  |     | NULL    |                |
| page_range         | varchar(512) | YES  |     | NULL    |                |
| serial_identifier  | varchar(512) | YES  |     | NULL    |                |
| uidset             | int(11)      | YES  | MUL | NULL    |                |
