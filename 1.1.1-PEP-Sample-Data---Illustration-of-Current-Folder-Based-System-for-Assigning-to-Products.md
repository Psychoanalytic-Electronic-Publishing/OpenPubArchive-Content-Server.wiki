PEP has a sample set of data in XML, PDF, and JPGs, available for development and testing purposes.  This page is written to describe the sample data, but it also illustrates our current folder system for assigning documents to "Products" and implied access rights (embargos).

**March 2020 UPDATE:** While this is still how the PEP Data is organized in a file system, OPAS actually loads all data to the Solr database, so a folder structure is not the key.  Also the OPAS system manages the embargo rights differently, as we have assigned rights management to an external part of the system (the account database).

### File organization
* Folder at top Level:
    * _PEPArchive (goes with the "PEPArchive" subscription enabled through SecureCenter (historical data before the embargo/wall). 
        * Within this and other folders, subfolders are by journal and volume
        * PEPArchive is most of PEP content, containing journals, books, and XML documents for videos.  (Note: videos are represented by a XML document with a callout to Wistia where they are stored. The XML document contains the transcription) 
        * The leading underscore in the folder name is just historical because with other folders potentially at the same level, the dash allows these to sort first (and together)
    * _PEPCurrent is the embargoed (newer) data, where people only see abstracts (99% of the users do not have access to data beyond abstracts here, some do, like PEP Board members and Journal publishers.  Basically, anyone who has PEPCurrent access in their SecureCenter subscription, but that's just the 1% for now.  Each January, we take the oldest of the embargoed years and move them into PEPArchive's tree, and then reindex.  They are then part of PEPArchive subscriptions.
    * _PEPFree data is completely available to anyone, without logging in
    * _PEPFuture is just available on our Staging site, for our testing.  That's where we keep journals that are not yet released and being loaded and tested._PEPOffsite is a small collection of articles we don't have presentation rights to, which only return bibliographic data, and a link to somewhere else on the internet, though they are full-text searched like other articles. Kind of like turning PEP-Web into Google.
    * _PEPSpecial is currently home to only IJPOpen, which is an XML metadata/PDF article data set that PEP-Web is set up such that the journal files out a form, with the metadata, and uploads the article in PDF, and it's published as a Abstract online, with a button for subscribers of an IJPOpen subscription to read the articles in PDF.  It's also full-text indexed (the PDFs and metadata).
    * _Graphics (folder is actually named "g", but I thought that might be confusing here) has all the graphics from PEP-Web articles.  The GVPi server links the callout of the unique file id (we call the PEP system IDs "locators", which for articles might be PPTX.032.0368A and for one of the internal graphics might be PPTX.032.0368A.F0002, the former which goes with the filename PPTX.032.0368A(bEXP_ARCH1).xml, and the latter goes with the file name PPTX.032.0368A.F0002.jpg
    * _PDFOriginals contains a sample of the original PDF files we make available.  They are kept in their own file tree, but the name matches the locator of an article, e.g., for the above example, the name would be PPTX.032.0368A.pdf.  Since the PDFs are relatively, large, I only included a small sample.  PEP-Web only provides the Download Original PDF link for articles which have a matching PDF file (locator).

Within all the article folders above, there can be books, journals, and videos (videos contain a callout to 3Play's media player).  All XML files use the same DTD.  ZBK.069 is a special book with the PEP-Glossary in it, where the other files make callouts to it.  

## PEP Subscription Model

* PEP Search is free to all, without logging in, all documents can be full-searched and a partial document read: the abstract,  summary, or in the absense of those two entities, the first page with a maximum limit on that page size. 

* Logged in users are authorized based on their subscription (or the institutional or group subscription):
    * PEP Archive - All documents, all journals, books and videos, completely readable except those embargoed (which are in the PEP-Current subtree)
    * IJP Open - this is a special journal which has it's own subscription in addition to being part of PEPArchive
        * This journal is PDF only (but metadata is included in XML for each)
        * This journal also has a Disqus section added after the presentation of each article
    * IJP Chinese - this is a special journal which has it's own subscription in addition to being part of PEPArchive
        * This journal is PDF only (but metadata is included in XML for each)
    * PEP-Video24 - This is for a 24 hour pass to the videos.  The videos are of course part of PEP Archive
    * PEP-Archive24 - This is for a 24 hour pass to the journals (ONLY) in PEP Archive. (Not books or videos.)

Looking at our product configuration versus the subscription model, although we currently put Books, Videos and Journals together under _PEPArchive, we could easily separate these into three different subtrees for clarity and potentially easier server implementation. 

**March 2020 Update**: It's under discussion whether IJPOpen and IJP Chinese may be moved to a separate system since they operate under completely different constraints.

