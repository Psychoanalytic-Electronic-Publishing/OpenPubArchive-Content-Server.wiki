Update: We have gotten beyond this design issue.  It was related to the field types we were using and the analyzers for those field types.  Not a problem anymore!  Not sure this page is worth keeping.

--------------------
In testing Solr's handling of PEP's XML data, I've run into a design issue, that with my more limited experience with Solr, I can't think of an optimized solution.  I will document it here, so it can be discussed and addressed.

At issue, in my testing, is that Solr wants to search the bare text, without tagging in order to correctly identify proximity matches, and to avoid matches based on the markup itself (since otherwise, it would just consider that as text).

The issue is:
   1) If you've searched the bare text, and found the relevant document, or parts of a document, how do you get the data back tagged for display (formatting via XSL/CSS)?
   2) And how to you figure out where the hit highlighting should be in the tagged document, since you need to display based on the tagged document, in order to apply a style sheet, but Solr is going to insert the tags in the bare text version that it searched.

So we are thus working with a "Plain Text Instance" (PTI) and a "Marked Up Instance" (MUI). For the document, and potentially for any "field" in the document in which you need the tagged version for match summary display, you need the two versions, and after Solr marks up the matches in the PTI, you need to identify what is marked up where, and map it to the MUI.

Alternatively, you could store the marked up version only in Solr as the complete document, and marked up fields as fields, and then, what comes back from Solr with markup for hit highlighting, will be ready to apply a stylesheet to, and display.  However, as this example shows below, the markup interferes with accurate searching.

Sample scenario (simple case): 

Suppose you want to find matching text for three terms in proximity in a paragraph.  In PEP's current PEP-Web system, this is shown here with the results:

Fig 1. PEP-Web showing user query
![PEP-Web Query](https://github.com/nrshapiro/openpubarchive/blob/master/images/PEP-Web%20Example%20Query.jpg)

Fig 2. PEP-Web showing document display with hit highlighting
![Document display with hit highlighting](https://github.com/nrshapiro/openpubarchive/blob/master/images/PEP-Web%20Query%20Document%20Display.jpg)

Let's look at the source file markup behind these paragraphs from PEP's XML (EXP_ARCH1) processed input documents.

Fig 3. PEP source XML document showing paragraph encoding for sample, as shown with formatting in Oxygen XML
![PEP XML Source File Excerpt Example](https://github.com/nrshapiro/openpubarchive/blob/master/images/PEP%20XML%20Source%20File%20Excerpt%20Example.jpg)

I submitted this fragment of a source document via PySolr to Solr and experimented with querying and hit highlighting.  This was just inserted into the one of the simple examples provided in Solr, with the definition of a quote field added as "text_general"

The first search I conducted was: 

   quotes:("patient's phobias" AND 'fainting attack')

This doesn't work, because of the XML tags between patients and phobias causes Solr not to recognize it as a phrase.  You can get it to work, using my second query, e.g.,

   quotes:("patient's phobias"~25 AND 'fainting attack'

This works because we set a wide lattitude in how close the words in the phrase have to be together (25).  This will thus include the document, but will also include many false positives.

Thus, to search fields in Solr, we will need to strip out the XML when adding it to the field.  We can do this in Python code, or using XSLT, or likely with a Solr filter.  Much of PEP's document XML is mixed models: for example, in paragraphs there can be forced formatting tags (e.g., bold-italic, or bi) or markup of a term, via impx (with specific classes in attributes).

A second related issue I've run into is that the XPathEntityProcessor, when ingesting a mixed model XML fragment, throws away data in the subtags, perhaps because of limited support for XPaths and XSLT (though it's possible it's just my understanding of how to set it up is wrong!)  So to use it, you can only identify fields which are CDATA only.  Other fields you would need to prestrip and thus feed them to Solr using the programmatic interface, e.g., Python.

## Design Decision Questions
   1) Do we store all plain text in Solr, figure out a way to map highlighting between plain text and XML (or XHTML), and then let the wrapping server code add these in, and pull the fragments out of the complete instance?  Or do we store everything fielded twice in Solr, one plain text for search and one marked up for summary and full document retrieval?  The latter approach might speed up summary result processing, since the server would not need to first map highlights and then pull fragments from the full XML source (as well as potentially remap to HTML) to send back to the client.  
   2) Should we just convert to XHTML on input, so the fragments are ready to return to the client (whichever way we decide).  Or do we make the client apply the XSLT for converting or styling (there will by styles to apply for display in either case, but the data coming back will be smaller and formatting should be quicker and simpler for clients)?

Perhaps this is something easy to handle in a completely different way in Solr.  I am just learning Solr.  But this isn't a problem one would face in other full-text systems, at least those that support XML, like DTSearch.