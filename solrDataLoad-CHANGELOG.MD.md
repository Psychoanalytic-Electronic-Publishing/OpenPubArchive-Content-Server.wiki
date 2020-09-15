# Running Changelog of the solrDataLoad source data load program

**In Progress** solrAWSLoader/solrXMLWebLoad changes
   - Moved the citation count routines from solrXMLWebLoad to the updateSolrViewData program so that citation counts can be updated along with  the views data on a weekly basis.

**2020.0914** New opasDataLoader
 - opasDataLoader for AWS S3 data.  This will hopefully eventually replace the solrXMLWebLoad which is currently only for loading the data from the drives on a local PC.  But opasDataLoader uses the opasFileSupport library which works for S3 and is slated to perform its functions in a file system independent manner.  But opasDataLoader has not been tested with sources on the local PC filesystem yet, so there will undoubtedly be problems and changes to come for that.  (Also, due to limitations in the S3 file info, and to simplify options, I removed a number of runtime options in opasDataLoader.  If these become important later, or for processing local data, I will have to add them back in.