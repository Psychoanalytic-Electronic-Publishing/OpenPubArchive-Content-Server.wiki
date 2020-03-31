In other areas of the Wiki, I describe the project phases in general terms.  This is more specifically a project plan, with specifics, and I will update as we move along.

The purpose of the below phases is to divide the project into smaller chunks which will allow us to:
1. distribute the effort
1. make sure we have made the right technology and development resource choices.  

### Phase I
Phase I was designed as a simple setup phase of the core technology on the server side.  It was designed to be lightweight because it is also a feasibility test of software choices; this phase may be repeated with different choices if it is determined that the selected components were not sufficient after this small setup/test.  Minor adjustments to choices may also be made dynamically in this phase (for example, switching engines to ElasticSearch rather than Solr).

#### Phase I Goals 
* Allow us to:
    * upload and index our XML and PDF data in Solr
    * test Solr full text retrieval based on the schema for index and stored fields, as well as full documents, which may, for example, be indexed but not stored. 
    * Make performance decisions, for example, whether to convert to HTML before indexing, or to index XML and dynamically convert to HTML on retrieval (potentially offering a choice of return format)

#### Phase I Deliverables and Activities:
1. Setup of AWS, potentially using Docker or similar to allow us (and as part of the open source theme) to port/replicate 
> **Update 20200331**: Docker can host all instances together, but we've found it easier to maintain as separate installs of MySQL, Solr, and the Python Server with FastAPI as each of these are separately updated.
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
    * A means to test retrieval of the loaded documents, potentially part of our API, if necessary, so that we can test not only documents/fields stored in Solr but anything that's just indexed and not stored.  Note that if the design includes data that's not stored, except for PDFs, we need hit highlighting.  This could be implemented by adapting a single REST endpoint from the current PEP API.
    * considerations and potential documentation in terms of data retrieval for our functional requirements 

#### Timing
Phase I should take around 3-4 weeks of development time.  However, it may require more as we encounter hurdles, or if there are technology switches within.

> **Update 20200331**: We use the Python 3 program solrXMLWebLoad instead to load data directly to the Solr server running in a Bitnami container on AWS.  The Original PDFs and graphics files are loaded to AWS S3 using the commercial sync program Goodsync.

### Phase II
Phase II could have been integrated with Phase I as both parts are essential for a useful server.  However, it was separated just to minimalize the effort required in Phase I to allow us to test the technology choices.

The key part of Phase II is to add an API (on top of Solr API) that we use to more simply write clients.  The model for this is the current PEP API.

We will develop new clients in Phase III

#### Phase II Goals
Phase II will allow us to: 
* Build the infrastructure for new user web apps and mobile app interfaces (clients) 
* Build the server into something ready for use, given clients
* More fully test that the retrieval assumptions and design meets requirements
* Add security layers and interfaces

#### Phase II Deliverables
* Implementation of a high level API for accessing the server (including both end-user and possibly admin)
* Addition of access/security protocols needed for library and institutional access, e.g., OpenAthens
* Develop SecurityCenter either standalone system or through API
* Prototype client(s) for demonstration and testing

#### Timing
* Phase II is expected to take around 8 weeks of development time

> **Update 20200331**:  The high level API from PEP-Web API 1.0 has been adopted with some minor changes.  To version it separately, it's been bumped to V2.  It's assumed as we move further along with a new client, more functions may be added and existing functions tweaked.  PEP's PEP-Easy UI app, which used V1 of the API, was modified SLIGHTLY to allow it to be used as a test front end.  Security profiles (i.e., SecurityCenter) were removed from the OPAS server design, and are now part of a separate Account System Software which will also be open source.  

### Phase III
#### Phase III Goals
Phase III will allow us to: 
* For the sponsor, PEP, build a replacement for PEP-Web (and if necessary, PEP-Easy)
    * better, modern interface
    * responsive
* Refine and implement enhanced features (if necessary) to the server, the API, and the security models
* Add reporting

#### Phase III Deliverables
* PEP-Web 2020 Client (web app) Beta Version
* Enhancements to the server and API
* Reports, including CounterReports

#### Timing
* Phase III is expected to take around 16-20 weeks of development time

> **Update 20200331**:  We are now starting Phase III  

### Phase IV
#### Phase IV Goals
* Beta testing client and server
* Final review of project
* Plan and potentially implement any needed Enhancements 
* Clean up, finalize, project documentation and open source launch
* Invite and encourage more participation

#### Phase IV Deliverables
* Beta bug base and corrections
* project documentation
* final versin 1.0 source code delivery
* final version 1.0 fielding

#### Timing
* Phase IV is expected to take around 8 weeks of testing, documentation, and development time
