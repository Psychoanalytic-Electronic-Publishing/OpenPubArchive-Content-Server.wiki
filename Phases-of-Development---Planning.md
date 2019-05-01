In other areas of the Wiki, I describe the project phases in general terms.  The purpose of the phases is to divide the project into smaller chunks which will allow us to:
1) distribute the effort and 
2) make sure we have made the right technology and development resources.

### Phase I
Phase I was designed as a simple setup phase of the core technology on the server side.

1. Setup of AWS, potentially using Docker or similar to allow us (and as part of the open source theme) to port/replicate 
2. Setup of Solr, designed with considerations in terms of data retrieval for our functional requirements which are summarized in this short document: 
    https://docs.google.com/document/d/1iZic7Y20SSy4puE7VuqRsG8fK_OsxP7ECfXEOEp60A4/edit#heading=h.dccim5ftz5uz
3. Deliverables to include, as part of a minimalistic working server:
    * a PEP-Specific Schema and design of workable indexing and retrieval system for our XML and PDF files with Solr
    * the security setup allowing definition of the necessary user roles for us to login, upload, and test
    * setup of the server side FTP file upload and intake process, to allow us to upload the data 
    * a means to initiate indexing and monitor progress
        * Currently, in PEP's existing system, we upload a go.txt file to the server and that starts it up; the process sends emails to designated addresses to report progress and final status/errors.  That's actually sufficient for Phase I
        * Alternatively, a button on a web page with some progress/completion....
        * Also, of course, access to the Solr admin pages.  
    In other words, we don't mean to replicate functionality in the Solr admin pages; but we want the admin workflow streamlined and easy, so that can be a consideration and discussion in the administrative design, much of which can be enhanced in later phases.
    * A means to test retrieval of the loaded documents, potentially part of our API, if necessary, so that we can test not only documents/fields stored in Solr but anything that's just indexed and not stored.  Note that if the design includes data that's not stored, except for PDFs, we need hit highlighting.
    * considerations and potential documentation in terms of data retrieval for our functional requirements which are summarized in this short document: 
    https://docs.google.com/document/d/1iZic7Y20SSy4puE7VuqRsG8fK_OsxP7ECfXEOEp60A4/edit#heading=h.dccim5ftz5uz

