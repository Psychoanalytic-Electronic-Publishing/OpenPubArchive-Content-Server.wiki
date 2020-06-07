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

* Name suffixes. When a field is represented in several forms, or where type matters in what Solr operations can be performed on it, a type suffix is added to at least one of them. 
  - **_xml** - Fields with xml data are suffixed _xml, for example, text_xml (whereas the field text is indexed, text_xml contains the full document data with the XML markup).
  - **_int** - For example, art_year and art_year_int.  
  - **_str** - for example, art_kwds (text_simple) and art_kwds_str (string).  The string option keeps multiword keywords together, whereas text fields like text_simple break them apart.

* Exceptions:

  The Solr schema has been evolving with our development and evolution of the search server. As such, there's not 100% name and rules consistency in it.  For example, we've changed data types for some fields, but unfortunately name changes and type changes often require a complete rebuild of the database which is time consuming.  We leave this to a final cleanup during the last alpha phases.  

  It's somewhat questionable in retrospect whether the art_ prefix is useful, or just adds an awkward overhead on naming.  Unfortunately, for the server which currently uses solrpy, the underscores in the field names interferes with some faceting options which would otherwise be available. Of course, the type suffixes invoke the same issue.

Fields without prefixes, of interest:

      - lang (paragraph level) vs art_lang (document level) 
      - reference_count - Number of references in the article (so should have been art_reference_count)

## Key (Important) Fields
### General Use
  - Important art_ fields:
      - **art_id** - this is similar, but differs from id; whereas id is unique for all Solr document records, art_id is the PEP identifier for an article and thus can exist for multiple records, if they represent the same article (e.g., level 1 records are at the document level, and level 2 record are at the paragraph level)
      - **art_level** - level 1 is at the top document level; level 2 is a paragraph; the parent_tag can be body (p_body) or a special zone like p_bib, p_quote, p_note, p_dialog, etc. Current counts (obtained by faceting parent_tag where q=art_level:1):
         - "p_body": 5737067
         - "p_bib": 1559065
         - "p_heading": 422115
         - "p_quote": 330540
         - "p_dialog": 118251
         - "p_poem": 110564
         - "p_summaries": 61509
         - "p_note": 55408
         - "p_appxs": 45115
         - "p_dream": 6192
         - "p_panel": 1487
         - "p_caption": 902
      - **authors** - Author names in string type, case sensitive.  Not a text field, must use wildcards, e.g., art_authors:Freud*
      - **art_authors** - Author names in string type, case insensitive. Not a text field, must use wildcards, e.g., art_authors:freud*
      - **art_sourcetype** - journal, book, or videostream 
      - **art_type** - One of the article types:
          - "ART":71969 (Scholarly Articles)
          - "REV":36556 (Reviews)
          - "ABS":10705 (Abstracts)
          - "COM":8749  (Commentaries)
          - "REP":3740  (Reports)
          - "ANN":1224  (Announcements)
          - "PRO":1222  (Profile: Bio, obituary, etc.)  
          - "SUP":699   (Publication Support such as list of editors, contributors, reviewers                          editorial board, editorial consultants.)
          - "ERA":298  (Errata)
          - "VID":93   (Videos)
          - "TOC":71   (Tables of Contents)
      - **art_issn** - ISSN Number for journals
      - **art_pgrg** - Page range
      - **art_iss** - Issue
      - **art_year** - Year (string), also **art_year_int** (integer)
      - **art_vol** - Volume
      - **art_lang** - Main language of article (lang is also at para level)
      - **art_kwds** - Keywords in the keywords section of some articles, for full-text search
      - **art_kwds_str** - Keywords as strings, to handle multiword keywords for faceting

  - Other fields of importance and interest:
      - **reference_count** - Number of references
      - **bib_authors** - Author names cited in bibliography
      - **bib_titles** - Titles in the bibliography
      - **bib_journaltitle** - Journals in the bibliography
      - **bib_titles** - Titles in the bibliography
      - **text** - Complete text of each document
      - **para** - Each paragraph in a document as it's own field: these are art_level:2
      - **lang** - The language tag for each paragraph: these are art_level:2
      - **parent_tag** - The context (parent XML tag) of each paragraph in a document.  (see art_level above for specifics)
      - **terms_highlighted** - Words with emphasis/highlighting, in case they are of interest
      - **glossary_terms** - Words tagged because they are in the PEP Consolidated Glossary
      - **glossary_group_terms** - Words that match glossary groups in the PEP Consolidated Glossary
      - **freuds_italics** - Words marked as freuds own emphasis/italics
      - **glossary_terms** - Words tagged because they are in the PEP Consolidated Glossary

  - Statistical fields:
      - **art_views_lastcalyear** - View counts for the previous calendar year
      - **art_views_last1mos** - View counts for the previous month
      - **art_views_last6mos** - View counts for the previous 6 months
      - **art_views_last12mos** - View counts for the previous 12 months
      - **art_cited_all** - Reference citation counts for this article
      - **art_cited_5** - Reference citation counts for this article in the past 5 years
      - **art_cited_10** - Reference citation counts for this article in the past 10 years
      - **art_cited_20** - Reference citation counts for this article in the past 20 years

### Fields for Faceting

Besides providing information about counts by these attributes of search results, faceting gives us information to show to the user and provide a mechanism to base "refinement" of results, per the [schema search requirements here](https://github.com/nrshapiro/openpubarchive/wiki/PEP-Search-Schema)(https://github.com/nrshapiro/openpubarchive/wiki/PEP-Search-Schema).  

  - art_source (string)**
  - art_lang (string)**
  - art_year (string)**
  - art_sourcetype (string)**
  - art_type (string)**
  - art_kwds_str (string)**
  - art_pgcount (int)
  - bib_authors  (string)
  - bib_title  (string)
  - bib_journaltitle  (string)
  - reference_count (int)
  - parent_tag (string)** (context of paragraphs)
  - art_vol (only meaningful when search is limited to one source)

** Required to provide refinement options to user (checkmark refinement)


