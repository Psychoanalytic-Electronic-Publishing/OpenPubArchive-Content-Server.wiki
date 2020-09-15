# Loading Data into the OpenPubArchive - opasDataLoad
## Introduction
OPAS - Open Publications-Archive Software - Document, Authors, and References Core Loader

Load articles into the Docs, Authors, and Glossary Solr cores and
load article information and bibliography entries into a MySQL database
(RDS or MySQL) as configured in localsecrets).

This data loader is specific to PEP Data and Bibliography schemas but can 
serve as a model or framework for other schema loaders.

Example Invocation:

        $ python opasDataLoader.py

        Use -h for help on arguments.
        
        (Requires Python 3.7)
        
Important option choices:
 -a          Force update of files (otherwise, only updated when the data is newer)
 --sub       Start with this subfolder of the root (can add sublevels to that)
 --key:      Do just one file with the specified PEP locator (e.g., --key AIM.076.0309A)
 --nocheck   Don't prompt whether to proceed after showing setting/option choices

Examples:
  Update all files from the root (default, pep-web-xml) down

     python opasDataLoader.py -a

  Starting two runs, one running the file list forward, the other backward.
  As long as you don't specify -a, they will skip the ones the other did when they eventually
  cross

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

Note:
  S3 is set up with subfolders _PEPArchive, _PEPCurrent, _PEPFree, _PEPOffsite
    under pep-web-xml to allow easy processing of one archive type using
    the --sub option
