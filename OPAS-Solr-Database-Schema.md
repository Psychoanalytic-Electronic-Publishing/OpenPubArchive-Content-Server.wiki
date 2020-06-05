# Introduction
Although the OPAS API simplifies many search operations, sometimes it's necessary to understand the fields available in the Solr Schema, for example, to select fields for faceting.  The complete schema is available in the main Github area for the three cores in the following files: 

1. MasterPEPWebDocsSchema.xml
2. MasterPEPWebAuthorsSchema.xml
3. MasterPEPWebGlossarySchema.xml

The primary core used in queries is the MasterPEPWebDocsSchema.  Note that these schemas are PEP specific, in at least that they are based on PEP requirements and the PEP's XML markup (pepkbd3.dtd).  But they could be used by others as is or generalized.

## Naming Conventions

Currently, the naming in the schema follows the general guideline which was based on working with multiple schemas.  

* Name Prefixes
  * **art_** is the prefix for article metadata fields, except for a few standard fields often used for Solr documents.  
    - Exceptions:
         - id - This uses the PEP document identifier, plus a suffix as necessary, since all recordss must have a unique ID.
         - title
         - authors
         - text - The full text of a document
         - file_size
         - file_last_modified
         - file_name
         - timestamp

  * **author_** for author specific data in the front matter
  * **bib_** for bibliographic specific data from the bibliography section

* Name suffixes.  

Where a field is represented in several forms, or where type matters in what Solr operations can be performed on it, a type suffix is added to at least one of them. 
  - **_xml** - Fields with xml data are suffixed _xml, for example, text_xml (whereas the field text is indexed, text_xml contains the full document data with the XML markup).
  - **_int** - For example, art_year and art_year_int.  
  - **_str** - for example, art_kwds (text_simple) and art_kwds_str (string).  The string option keeps multiword keywords together, whereas text fields like text_simple break them apart.

* Exceptions:

  The Solr schema has been evolving with our development and evolution of the search server. As such, there's not 100% name and rules consistency in it.  For example, we've changed data types for some fields, but unfortunately name changes and type changes often require a complete rebuild of the database which is time consuming.  We leave this to a final cleanup during the last alpha phases.  

  It's somewhat questionable in retrospect whether the art_ prefix is useful, or just adds an awkward overhead on naming.  Unfortunately, for the server which currently uses solrpy, the underscores in the field names interferes with some faceting options which would otherwise be available. Of course, the type suffixes invoke the same issue.

There's some non-prefixed names:
      - lang (paragraph level) vs art_lang (document level) 



and some exceptions:
      - reference_count - Number of references in the article (so should have been art_reference_count)


## Key Fields
### General Use
  - Important art_ fields:
      - art_id - this is similar, but differs from id; whereas id is unique for all solr document records, art_id is the PEP identifier for an article and thus can exist for multiple records, if they represent the same article (e.g., level 1 records are at the document level, and level 2 record are at the paragraph level)

### Faceting



