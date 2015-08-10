## Introduction
Pending a full schema diagram, the arachadmin database is documented here.  Each table is documented on its own wiki page.  The page includes a description, a breakdown of the columns, and a snapshot count (which may not be completely current) of the number of rows.  Not every table is currently populated - some are leftover experiments that haven't been removed yet, others support features that aren't fully implemented yet (e.g., the `evidence_codes` table).

Note that all tables use an integer id column as their primary index (even when unique global identifiers, such as URI's are available).  This is a requirement of the web2py platform used for the arachadmin application.  Note that foreign keys (currently without exception) always refer to the integer key of the linked table - thus this is not mentioned in the key column's description.

## List of Tables
* [author](https://github.com/pmidford/arachadmin/wiki/author-table)
* [author_merge](https://github.com/pmidford/arachadmin/wiki/author_merge-table)
* [authority](https://github.com/pmidford/arachadmin/wiki/authority-table)
* [authorship](https://github.com/pmidford/arachadmin/wiki/authorship-table)
* [claim](https://github.com/pmidford/arachadmin/wiki/claim-table)
* [domain](https://github.com/pmidford/arachadmin/wiki/Domain-Table)
* [evidence_code](https://github.com/pmidford/arachadmin/wiki/evidence_code-table)
* [individual](https://github.com/pmidford/arachadmin/wiki/individual-table)
* [individual2narrative](https://github.com/pmidford/arachadmin/wiki/individual2narrative-table)
* [narrative](https://github.com/pmidford/arachadmin/wiki/narrative-table)
* [ontology_processing](https://github.com/pmidford/arachadmin/wiki/ontology_processing-table)
* [ontology_source](https://github.com/pmidford/arachadmin/wiki/ontology_source-table)
* [participant](https://github.com/pmidford/arachadmin/wiki/participant-table)
* [participant2claim](https://github.com/pmidford/arachadmin/wiki/participant2claim-table)
* [participant_element](https://github.com/pmidford/arachadmin/wiki/participant_element-table)
* [participant_link](https://github.com/pmidford/arachadmin/wiki/participant_link-table)
* [participant_type](https://github.com/pmidford/arachadmin/wiki/participant_type-table)
* [pelement2individual](https://github.com/pmidford/arachadmin/wiki/pelement2individual-table)
* [pelement2term](https://github.com/pmidford/arachadmin/wiki/pelement2term-table)
* [property](https://github.com/pmidford/arachadmin/wiki/property-table)
* [publication](https://github.com/pmidford/arachadmin/wiki/publication-table)
* [publication_curation](https://github.com/pmidford/arachadmin/wiki/publication_curation-table)
* [synonym](https://github.com/pmidford/arachadmin/wiki/synonym-table)
* [taxon](https://github.com/pmidford/arachadmin/wiki/taxon-table)
* [taxonomy_authority](https://github.com/pmidford/arachadmin/wiki/taxonomy_authority-table)
* [term](https://github.com/pmidford/arachadmin/wiki/term-table)
* [term_synonym](https://github.com/pmidford/arachadmin/wiki/term_synonyms-table)
* [term_usage](https://github.com/pmidford/arachadmin/wiki/term_usage-table)
* [uidset](https://github.com/pmidford/arachadmin/wiki/uidset-table)

This page last updated 9 August 2015