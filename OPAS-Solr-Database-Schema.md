# Introduction
Although the OPAS API simplifies many search operations, sometimes it's necessary to understand the fields available in the Solr Schema, for example, to select fields for faceting.  The complete schema is available in the main GIT area for the three cores: 

1. MasterPEPWebDocsSchema.xml
2. MasterPEPWebAuthorsSchema.xml
3. MasterPEPWebGlossarySchema.xml

The primary core used in queries is of course the MasterPEPWebDocsSchema.  Note that these schemas are PEP specific, but they could be generalized.

## Naming Conventions

Currently, the naming in the schema follows the general guideline which was based on working with multiple schemas.  
* Name Prefixes
  * art_ is the prefix for article level fields, except for a few standard fields often used for Solr documents.  In hindsight, I wish I had used the prefix doc_ rather than art_ (which stands for article), or better yet, no prefix at all, since I don't think it's important to prefix the names at that level.  This can of course be changed before the final alpha after some discussion.
    - Exceptions:
         - id - This uses the PEP document identifier, plus a suffix as necessary, since all recordss must have a unique ID.
         - title
         - authors
         - text - The full text of a document
         - file_size
         - file_last_modified
         - file_name
         - timestamp

* Name suffixes

## Key Fields
### General Use
  - Important art_ fields:
      - art_id - this is similar, but differs from id; whereas id is unique for all solr document records, art_id is the PEP identifier for an article and thus can exist for multiple records, if they represent the same article (e.g., level 1 records are at the document level, and level 2 record are at the paragraph level)

### Faceting



