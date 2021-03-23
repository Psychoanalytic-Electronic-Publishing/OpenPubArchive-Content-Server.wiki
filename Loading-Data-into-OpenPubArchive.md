This documentation is hosted at: https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/Loading-Data-into-OpenPubArchive

# Introduction

There are two parts to the data load:
  - Loading the main data into cores: Docs, Authors, and Glossary*
  - Updating the Docs core with statistical data
   
  (*Note: The old References core is no longer used, it's replaced by RDS/MySQL for that function).

The repository includes two programs for loading data and updating statistical data into the default (PEP-based) cores: 
  - loader: opasDataLoader.py
      - This program loads articles into the Docs, Authors, and Glossary Solr cores and
loads the article table and the bibliography tables in the RDS/MySQL database Opascentral.  These tables, along with the session info tables, are used for later statistical cross-tabs that are then used to update the fields in Solr via the opasDataUpdateStat program described below.
      - It also creates an xml list of updated issues (e.g., updated_issues_20201208-225019) in a subfolder of the app folder that can be used for sending out update notices.

  - updater: opasDataUpdateStat.py 
      - This program updates the statistical data in the records of the Docs core.  The statistical data is collected in the MySQL database in RDS.
          - view count data
          - citation count data 

The setup of the cores and RDS database are configured in localsecrets.  The settings are 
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

See opasDataUpdateStat change log

https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/opasDataUpdateStat-CHANGELOG.MD

# Setup

These programs are installed as part of the OPAS server respository files.  They require several OPAS libraries in folder _lib_.
Like OPAS, it requires Python 3.7 or later.

# Invocation

        $ python opasDataLoader.py
        $ python opasDataUpdateStat.py
        
Most useful option choices:
```
** Common options **
  -l LOGLEVEL, --loglevel=LOGLEVEL          Level at which events should be logged (DEBUG, INFO, WARNING, ERROR)
  -h, --help                                Show option choices and a help message, and exit

** opasDataUpdateStat only **
 -all                                       Update both citation and views [without this, only views are updated]

** opasDataLoader only **
  -a, --allfiles                            Option to force all files to be updated on the
                                            specified cores.
  --nocheck                                 Don't prompt whether to proceed.
  --sub subfolder/path                      Start with this subfolder of the root (can add sublevels to that)
  --key                                     Do just one file with the specified PEP locator (e.g., --key AIM.076.0309A)
  --resetcores                              Reset all the cores (clear all data).  Does not clear the SQL database.
  --key=FILE_KEY                            Key for a single file to process, e.g., AIM.076.0269A.
                                            Use in conjunction with --sub for faster processing of
                                            single files on AWS
  -d ROOTFOLDER, --dataroot=ROOTFOLDER      Root folder path where input data is located
  -r, --reverse                             Whether to run the files selected in reverse
  --resetcore                               reset the data in the selected cores (author core is
                                            reset with the fulltext core).
  --verbose                                 Display detailed status and operational timing info as load
```

# PEP's Data Set

PEP's S3 storage is setup with a XML root folder as pep-web-xml.  There are four subfolders which reflect the collections of the data set:
  - _PEPArchive               `    =    articles which are not embargoed, require a subscription to read full-text`
  - _PEPCurrent               `    =    articles which are embargoed for 3-5 years`
  - _PEPFree                  `    =    articles which are available full-text without a subscription`
  - _PEPOffsite               `    =    articles can be in a search result set, but can't be shown.  Instead a link to the original source is provided`

**IMPORTANT NOTE:  Moving files from one set to the other changes the access implied.**

# Example Invocations

  Force Update all files from the root and down (default, set in localsecrets, pep-web-xml), and don't prompt for confirmation of settings:

     $ python opasDataLoader.py -a --nocheck

  Starting two runs, one running the file list forward, the other backward.
  As long as you don't use option -a, when they cross, they will skip over any input files done by the other. 
  Of course, you can generalize this to even more instances.

     $ python opasDataLoader.py 
     $ python opasDataLoader.py --reverse

  Run the updater to add both citations and document views data

     $ python opasDataUpdateStat.py --all

  Run the updater to add just the new document views data

     $ python opasDataUpdateStat.py

  Add new files and update any changed files for _PEPCurrent

     $ python opasDataLoader.py --sub _PEPCurrent

  Force update all of _PEPCurrent

     $ python opasDataLoader.py -a --sub _PEPCurrent

  Add new files and update any changed files for a particular journal (IJP in this case)

     $ python opasDataLoader.py --sub _PEPCurrent/IJP

  Force update all files for a particular journal

     $ python opasDataLoader.py -a --sub _PEPCurrent/IJP

  Update all files that are newer in S3 than what's in Solr

     $ python opasDataLoader.py

  Update one file if newer than in Solr:

     $ python opasDataLoader.py --key AIM.076.0309A --sub _PEPCurrent

  Force Update one file:

     $ python opasDataLoader.py -a --key AIM.076.0309A --sub _PEPCurrent

