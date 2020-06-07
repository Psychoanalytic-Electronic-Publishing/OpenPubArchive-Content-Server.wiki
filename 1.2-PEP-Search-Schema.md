While the platform is meant to be set up to be generalized for any journal XML document definitions (e.g, JATS), we will start focused on a single case, the PEP-Web XML DTD format for articles (we break up everything into articles).  

The current DTD for that is here: http://peparchive.org/pepa1dtd/pepkbd3.dtd

A large part of Phase I is to develop a means to import our documents based on this DTD into Solr, and develop the Solr schema that allows us to do field specific and document global searching.  Note that PEP has posted a brief requirements document which describes PEP's specific needs in the full system which led to this open source project [here](https://docs.google.com/document/d/1iZic7Y20SSy4puE7VuqRsG8fK_OsxP7ECfXEOEp60A4/edit#heading=h.dccim5ftz5uz).  The current PEP API and PEP-Web should also be considered in the final design of the schema for data and search requirements, since they illustrates a significant (though not total) what PEP needs to search and request in return.

To help quickly understand the PEP fields we use for searching, we have developed a list/inventory of specific fields we currently search (and ones we see as important for this system that we don't currently search).

Here's the core of what we need to search by, for Phase I, you can see most of this in our current system, but there are some extensions here:

- Author name (all and in part, last name, last name with initials, first name, etc, wildcards too)
- Title (including any subtitle - all and in part, wildcards too). 
- Source
    * By grouping: All Journals, All books, All videostreams, by our indexed "offlsite" articles)
    * Limit to individual journals, or a selection of these
    * Limit to a specific books, or a selection of these (for Freud SE and GW the vols are considered one book)
Language (individual, but might be nice to offer multiple selection too)
Article Type (attribute arttype in the DTD)
Year (specific, range/between, after a date, or before a date)
    * We should include year in faceted search
Volume (artvol in the DTD, or range type search. Wildcards should be also accepted since the number can have a suffix)
Issue (artiss in the DTD, , or range type search. Wildcards should be also accepted since the number can have a suffix)
Word search, phrase search, proximity search in the following area of the document (each of the preceding should allow wildcards):
    * Whole article
    * Qualified Divisions of an article (like JATs, we have a Section concept (our tag is unit and to a lesser extent grp).  
       - Attributes and following tags control context of these sections, for example, units (sections) can have a title (h1 that follows) and authors (aut following h1)
       - units can be nested articles, e.g., in a letters to the editor or reviews article
    * within a paragraph (p)
    * within tags dreams, poem, dialog
      - also within those, ability to search the source, i.e., tag src
    * within any specific subparagraph type (att type of sp) or multiple of the following: a dialog, quote, dream, stat, other
        - This should be included in a faceted search too
        - Note, that the "type" attribute of p (para) should also be included in case these are marked as above, though not a value with listed choices in the DTD like subpara (sp)
    * within the bibliography
 
Some additional fields we don't currently search but should be included in our schema for Solr:

- Section Title (in potentially two places: tag sectitle and artinfo attr newsecnm)
- Section Editors (marked up same as authors in an <aut> tag)
- Article Page start (range search)
- Table and figure titles
- Number of tables
   * faceted for classification of # articles with # tables
- Number of figures
    * faceted for classification of # articles with # figures
- Biblio reference count (be entries in bib, should include be and binc in footnotes too)
    * Should be faceted...e.g., journal articles with various counts of references
- Glossary terms (and potentially other types marked up via impx and dictentry)
    * Should be faceted
- Glossary definition text (associated with terms)
- abstract and summaries
- Footnotes
    * This may not be important enough to include, but why not)
- revision description (tag revdesc)

Note that some of these won't be seen by the end user, but are useful in clients and in searches by production staff (e.g., revision description)

Implied in this is that we will be able to query by boolean combinations of fields.

Planning for return data based on DTD fielding and return by logical sections (fields and also larger sectioning like Unit must be taken into account in the schema and indexing design, as well as accurately identifying terms and phrases which matched the query (and only terms that actually matched the criteria should be included).
