## Running Changelog of the opasDataLoader source data load program

(maintained at https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/opasDataLoader-CHANGELOG.MD)

Note that the OpenPubArchive Server code change log is here: https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/OpenPubArchive-Content-Server-CHANGELOG.md)

**In Progress** opasDataLoader/solrXMLWebLoad changes

**2020.0915**
- Support for local data (PC drive) as source (tested only under Windows 10)
- Issue on PC:
   - Watchtower complains it can't write to AWS logs.

**2020.0914** New opasDataLoader
 - First version, support for AWS S3 data source
 - opasDataLoader for AWS S3 data.  This will eventually replace the solrXMLWebLoad which is currently only for loading the data from the drives on a local PC.  But opasDataLoader uses the opasFileSupport library which works for S3 and is slated to perform its functions in a file system independent manner.  (Due to limitations in the S3 file info, and to simplify options, I removed a number of runtime options in opasDataLoader.  If these become important later, or for processing local data, I will have to add them back in.)   
- Earlier, I moved the citation count routines from solrXMLWebLoad to the updateSolrViewData program so that citation counts can be updated along with  the views data on a weekly basis.  This is also the case for opasDataLoad
