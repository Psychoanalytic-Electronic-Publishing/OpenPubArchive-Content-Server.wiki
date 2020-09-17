This documentation is hosted at: https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/Loading-Data-into-OpenPubArchive

# Introduction

There are two parts to the data load:
  - Loading the main data into cores: Docs, Authors, and Glossary*
  - Updating the Docs core with statistical data
   
  (*Note: The old References core is no longer used, it's replaced by RDS for that function).

The repository includes two programs for loading data and updating statistical data into the default (PEP-based) cores: 
  - loader: opasDataLoader.py
      - This program loads articles into the Docs, Authors, and Glossary Solr cores and
loads article information and bibliography entries into the MySQL database
(RDS or MySQL).

  - updater: updateSolrViewData.py 
      - This program updates the statistical data in the records of the Docs core.  The statistical data is collected in the MySQL database in RDS.
          - view count data
          - citation count data 

The setup of the cores and MySQL database are configured in localsecrets.  The settings are 
as configured (shared) with the OPAS Server. 

If the server settings in localsecrets specifies an `S3_KEY`, and credentials in `S3_SECRET`, then _AWS S3_ is used as the data source.
The root path of the data default to the XML_ORIGINALS_PATH setting, e.g.:

    XML_ORIGINALS_PATH = "pep-web-xml"

This can be overridden using the -d option on invocation.

This data loader is specific to PEP Data and Bibliography schemas but can 
serve as a model or framework for other schema loaders.

# Version History

See OpasDataLoader change log

https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/opasDataLoad-CHANGELOG.MD

# Setup

The program is installed as part of the OPAS server respository files.  The program requires several OPAS libraries in folder _lib_.
Like OPAS, it requires Python 3.7 or later.

# Example Invocations

        $ python opasDataLoader.py
        
Most useful option choices:
```
 -a                     Force update of files (otherwise, only updated when the data is newer)
 --sub subfolder/path   Start with this subfolder of the root (can add sublevels to that)
 --key                  Do just one file with the specified PEP locator (e.g., --key AIM.076.0309A)
 --nocheck              Don't prompt whether to proceed after showing setting/option choices
 --resetcores           Reset all the cores (clear all data).  Does not clear the SQL database.

```

Full Set of Options
```
Options:
  --version                                 Show program's version number and exit
  -h, --help                                Show this help message and exit
  -a, --allfiles                            Option to force all files to be updated on the
                                             specified cores.
  --after=CREATED_AFTER                     Load files created or modifed after this datetime (use
                                                                                YYYY-MM-DD format).
  -d ROOTFOLDER, --dataroot=ROOTFOLDER      Root folder path where input data is located
  --key=FILE_KEY                            Key for a single file to process, e.g., AIM.076.0269A.
                                            Use in conjunction with --sub for faster processing of
                                            single files on AWS
  -l LOGLEVEL, --loglevel=LOGLEVEL          Level at which events should be logged (DEBUG, INFO,
  --logfile=LOGFILE                         Logfile name with full path where events should be logged
  --nocheck                                 Don't prompt whether to proceed.
  --pw=HTTPPASSWORD                         Password for the server
  -r, --reverse                             Whether to run the files selected in reverse
  --resetcore                               reset the data in the selected cores (author core is
                                            reset with the fulltext core).
  --sub=SUBFOLDER                           Sub folder of root folder specified via -d to process
  --test                                    Run Doctests
  --userid=HTTPUSERID                       UserID for the server
  --verbose                                 Display detailed status and operational timing info as load
                                            progresses.
```



# PEP Common Invocation Examples

PEP's S3 storage is setup with a XML root folder as pep-web-xml.  There are four subfolders which reflect the collections of the data set:
```
  _PEPArchive
  _PEPCurrent
  _PEPFree
  _PEPOffsite
```
  Force Update all files from the root and down (default, set in localsecrets, pep-web-xml)

     python opasDataLoader.py -a --nocheck

  Starting two runs, one running the file list forward, the other backward.
  As long as you don't use option -a, when they cross, they will skip over any input files done by the other. 
  Of course, you can generalize this to even more instances.

     python opasDataLoader.py 
     python opasDataLoader.py --reverse

  Update all of _PEPCurrent

     python opasDataLoader.py -a --sub _PEPCurrent

  Update files for a particular journal

     python opasDataLoader.py -a --sub _PEPCurrent/IJP

  Update all files that are newer in S3 than what's in Solr

     python opasDataLoader.py

  Update one file:

     python opasDataLoader.py -a --key AIM.076.0309A --sub _PEPCurrent

# Status
## Current
The program is tested as far as running on a PC and accessing S3, Solr, and RDS remotely (it still needs testing running on AWS).  It currently supports all OPAS Server compatible setups of Solr and MySQL or RDS databases. 
## Future
It's planned to be able to also load data from a local disk drive on a stand-alone PC (e.g., Windows PC), simply by changing localsecrets settings.  