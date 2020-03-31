# **Welcome to the Open-Pub-Archive Software (OPAS) wiki!**

Open Publications Archive Software (OPAS, working Acronym for project) - Software for online publishing of journal archives

The purpose of this project is to produce software to publish an archive of journals to the web. The first version is based on the requirements of Psychoanalytic Electronic Publishing (PEP), a non-profit company, who currently operate www.PEP-Web.org via commercial software to publish journals and books in the subject domain of Psychoanalysis. The goal is to rebuild and replace that software with a completely open source alternative. This project is sponsored and directed initially by PEP.

While the software that's part of this project is open source, the content any implementation may host does not need to be free or open source. In the case of PEP, the content to be hosted is not, which will drive at least the default configuration described below.

The goal is to build a server, written in Python and based on the Apache Solr search engine. It will have a RESTful API, so that various clients can be written, which may be modules in this project or separate projects.

The server will permit the upload of documents in XML as a core format. (A starting list of fields import to project sponsor PEP, from their DTD, can be seen [[here|PEP Search Schema]]). The server will convert to HTML on the fly or plain text using XSLT style sheets. 

### Current Status

As of March 31, 2020, the AWS branch of the repository now contains Alpha 3 of the server, with a v2 iteration of the restful interface.  A PEP specific load program loads data per the current PEP-Web formats, which is per PEP's own DTD.  The schema is currently based on that DTD.
  
Although originally it was thought that files would be loaded to FTP and then ingestion from an online process started, early work suggests that the speed is about the same to simply run an ingestion program and remotely upload to the storage/indexing engine directly.  Either way can be used by others adapting the system.  

Since the ingestion programs must work with the input DTD and the Solr schema used, they are database specific.  The current ingestion program, is PEP KBD3 DTD specific as is the implemented Solr schema.  

A more generic approach would change to a standard DTD/Schema like JATS, but PEP currently has it's own custom document DTD.

The OPAS server is only part of the full system.  The OPAS system currently allows open access to information at the abstract, and potentially, full-text level.  Our current design separates the authentication system completely which is only used when full-text access for a restricted document is requested.  This aspect of the system has not yet been implemented though, and the Alpha 3 OPAS server still supports direct login.

Also separate is whatever user interface Client App provides the input and presentation controls for the user to access the documents.

The current block diagram of the system is below:

![alt text](https://github.com/nrshapiro/openpubarchive/blob/aws/OPAS_Modules_and_Data_Flow.gif "System architecture overview")
