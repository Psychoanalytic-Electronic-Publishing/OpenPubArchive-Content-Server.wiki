While the platform is meant to be set up to be generalized for any journal XML document definitions (e.g, JATS), we will start with a single case, the PEP-Web XML format for articles (we break up everything into articles).  

The current DTD for that is here: http://peparchive.org/pepa1dtd/pepkbd3.dtd

A large part of Phase I is to develop a means to import our documents based on this DTD into Solr, and develop the Solr schema that allows us to do field specific and document global searching.  Note that PEP has posted a requirements document which describes PEP's specific needs in the full system here: 

To help quickly understand the PEP fields we use for searching, we have developed a list/inventory of specific fields we currently search (and ones we see as important for this system that we don't currently search).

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
    * within a paragraph (p)
    * within tags dreams, poem, dialog
      o also within those, ability to search the source, i.e., tag src
    * within any specific subparagraph type (att type of sp) or multiple of the following: a dialog, quote, dream, stat, other
        o This should be included in a faceted search too
        o Note, that the "type" attribute of p (para) should also be included in case these are marked as above, though not a value with listed choices in the DTD like subpara (sp)
    * within the bibliography
 

