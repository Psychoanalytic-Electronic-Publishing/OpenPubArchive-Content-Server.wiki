As we are designing OPAS Solr to meet the requirements of PEP-Web, the initial schemas for Solr are PEP-Web centric.  Later, we will extend and generalize the schema.

Currently, the design involves FOUR Solr cores (databases):

   - Full-text Docs - this is the core schema for our main documents, which in PEP-Web maps to an Article.  However, elements in the article are multivalued, which is fine for search but not as good for data extraction and faceting.  Hence the other schemas for multivalued items.  

   - References - this core has as the basic entity  a single reference.  Thus each articles references are spread across multiple docs in this core.  This design will let us use faceting and search to research and gain new insights into references, for example, we can see which articles are referenced most, and examine the trend by year or source of the citing article.

   - Authors - this core has a single article author as the basic entity.  Author docs in the core are not necessarily unique, since there's a record for each author in each document, and a particular author may occur in more than one.  Having a separate Authors core is necessary for the author index, and it will also give us more control and more options for searching and examining publication trends for authors.

   - Glossary Entries - this core has a single PEP Consolidate Glossary entry as the basic entity.  On PEP-Web today, we simply jump to the page in the PEP Glossary with the entry, or pop it an excerpt of it in a window.  Breaking up the Consolidated Glossary into segments will make it easier to call up a single entry quickly, as well as to search and get better summaries of matching items.