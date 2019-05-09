In testing Solr's handling of PEP's XML data, I've run into a design issue, that with my more limited experience with Solr, I can't think of an optimized solution.  I will document it here, so it can be discussed and addressed.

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

The question then becomes:
   1) If you've searched the bare text, and found the relevant document, or parts of a document, how do you get the data back tagged for display (formatting via XSL/CSS)?
   2) And how to you figure out where the hit highlighting should be?
