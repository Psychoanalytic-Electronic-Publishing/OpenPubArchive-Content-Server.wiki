Work In Progress...starting with an outline
  - Removed examples: Examples were unreadable...table formatting limited here.  Find another way...perhaps a link to Google sheets

# Introduction
This document is to try and guide developers in the use of the facilities of the OpenPubArchive (OPAS) API

# API_Keys
Currently, almost all of the functionality of the API is open to any client app without registration.  This may change in the future, if it is determined that for security reasons, it is better to have apps register to use the functionality.  That doesn't mean it will not be open for usage...only that the API requires traceability for usage.

# Client ID and Session ID

If you are writing a client for one of our installations (instances) of the OpenPubArchive we require that you supply a client id and session id so that we may collect usage statistics.  Also, for operations under /v2/Documents which require permissions, these are used to verify document access permissions with the authentication server for the current client user.  For this usage, `client-session` should be the session id assigned to the user by the authentication server (in our case PaDS).

# Searching

The OPAS API provides traditional publication based schema-centric access to online books, journals, and transcripted videos.  Full-text search across entire documents, zoned search, and metadata search for document regions are supported by the schemas.  The full-text data is stored in the database itself, as XML.  Images are stored externally.  The XML is parsed using a schema and XML DTD specific program.  The server supports on demand conversion of the XML to HTML, as well as to ePUB and PDF formats.

The DTD for documents is the PEPXML DTD. This is a simple, basic DTD that has served the needs of PEP for it's document representation.  In the future, we hope to use other DTDs, particularly the standard JATS DTDs.

Data is loaded into three schemas, one for each of the active Solr Cores.  
1) SOLR_DOCS - Each record in the core holds metadata and a full-text XML document, along with a subdocument for each paragraph, and one for view statistics (so it can be updated).  Since our target is publications, we often use a less generic term and refer to each document as an article.  For simplicity, books and videos are also referred to as articles in the schema.  This has a lot to do with 20 years of database history for PEP.  In the future, we may choose to go with the more generic "document" terminology.
2) SOLR_AUTHORS - Each record in the core holds information on an author from the SOLR_DOCS database
3) SOLR_GLOSSARY - Each record in the core holds an entry from a industry specific glossary  In PEP's case, it's the consolidated Psychoanalytic glossary, which is comprised of four published glossaries, integrated by concepts and terms.

## Types of Searches
### Text Vs. Metadata
#### Metadata 
Many of the fields in the schema represent metadata of the documents, various front-matter including document titles, author information, publication dates, source names (e.g., journal title or book titles), article type classifications, e.g., a scholarly article, 'abstract', 'announcement', 'commentary', 'errata',  'profile', 'report', or 'review'.  Some statistical data, count of references, length of article, date of last upload, 
#### Body Text
Other fields represent the body of the document, the complete textual content, semantic "zones" related to psychoanalysis and other fields: quotes, dreams, dialogs, references, figure captions, tables, keyword lists, etc. 

### Searching the Entire Document
As mentioned, the full-text of the document is available for searching in a single field, "text".  This includes everything in the document, from front-matter to references through any appendixes in the document.

The full-text of the document can be easily searched using the query parameters of the endpoint `/v2/Database/Search`.  This is the main search endpoint, and most of the other document search endpoints (other than `/v2/Database/Advanced` and `/v2/Database/Extended` endpoints are just convenience and compatibility endpoints and use the same common code. 

The `/v2/Database/Search` query parameters are defined to help developers populate the semantic search fields without knowing the specifics of the schema.  They are named by using general document metadata conceptual names, and of course, text conceptual names.

The query parameter fulltext1 is represents the full-text of the document, from start to finish. However, it does permit the use of embedded schema fields, using basic Solr syntax, to restrict the search zone to a part of the document, as long as it correctly maps to a schema field (which are full-text extracts of parts of the document for relevant data).  You can use other basic solr syntax here to query phrases (surround by quotes), booleans (use and/or and parentheses as necessary to do boolean combinations of terms).  

`Implementation Note: Not, or Solr's not syntax, a - before a term, does not work in this field currently).  This shall be addressed at a later time.`

Note that fulltext1 searches for these terms, anywhere in the text field, the full document, unless you specify a schema field name such as:

`title:hatred` in the field, or a combination of these, e.g., `title:hatred and text:depression`.


### Paragraph Search

### Searching By Zones
### User Search Aids
#### Search Analysis
#### Term Lists
#### Word Wheel
## Using Search Query Parameters
### /v2/Database/Search
## Using Search Query Term Lists
# Advanced Searching
## Using Advanced Search
## Retrieving Documents
Full-Text Retrieval
## /v2/Database/AdvancedSearch
## /v2/Database/ExtendedSearch
# Examples
