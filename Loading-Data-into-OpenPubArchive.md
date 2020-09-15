This documentation is hosted at: https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/Loading-Data-into-OpenPubArchive

# Introduction

The repository includes a program for loading data into the default (PEP-based) schema, _opasDataLoader_

This program loads articles into the Docs, Authors, and Glossary Solr cores and
loads article information and bibliography entries into the MySQL database
(RDS or MySQL).

The setup of the cores and MySQL database are configured in localsecrets.  The settings are 
as configured (shared) with the OPAS Server. 

If the server settings in localsecrets specifies an S3_KEY, and credentials such as S3_SECRET, S3 is used as the data source.
The root path of the data default to the XML_ORIGINALS_PATH setting, e.g.:

    XML_ORIGINALS_PATH = "pep-web-xml"

This can be overridden using the -d option on invocation.

This data loader is specific to PEP Data and Bibliography schemas but can 
serve as a model or framework for other schema loaders.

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

Common Invocation Examples:
  Force Update all files from the root and down (default, set in localsecrets, pep-web-xml)

     python opasDataLoader.py -a --nocheck

  Starting two runs, one running the file list forward, the other backward.
  As long as you don't use option -a, when they cross, they will skip over any input files done by the other. 
  Of course, you can generalize this to even more instances.

     python opasDataLoader.py 
     python opasDataLoader.py --reverse

  Update all of PEPCurrent

     python opasDataLoader.py -a --sub _PEPCurrent

  Update files for a particular journal

     python opasDataLoader.py -a --sub _PEPCurrent/IJP

  Update all files that are newer in S3 than what's in Solr

     python opasDataLoader.py

  Update one file:

     python opasDataLoader.py -a --key AIM.076.0309A --sub _PEPCurrent

## Note for PEP Usage:
  S3 is set up with subfolders _PEPArchive, _PEPCurrent, _PEPFree, _PEPOffsite
    under pep-web-xml to allow easy processing of one archive type using
    the --sub option

# Status
## Current
The program is tested as far as running on a PC and accessing S3, Solr, and RDS remotely (it still needs testing running on AWS).  It currently supports all OPAS Server compatible setups of Solr and MySQL or RDS databases. 
## Future
It's planned to be able to also load data from a local disk drive on a stand-alone PC (e.g., Windows PC), simply by changing localsecrets settings.  