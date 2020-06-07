Since we have a working system that can be explored at pep-web.org, this document is designed as a very brief overview of the system, where all the features mentioned are the base requirements of the new system.

## 1. PEP - Psychoanalytic Electronic Publishing

PEP is a non-profit organization formed for the purpose of providing a full-text historical archive of psychoanalytic literature, originally known as PEP-Archive.  The first version of the PEP-Archive was delivered on CD-ROM using Folio Views in 1998.  PEP began migration to the Web in 2008, and when the system became fully functional, discontinued the CD-ROM equivalent.

## 2. PEP-Web System Overview

PEP-Web (pep-web.org) is an online journal, book, and video archive of classic and continuing Psychoanalytic publications.  It features both a browsable interface by source (e.g., Journal volume and issue, or book) and complete full-text (inverted index) search as well as fielded search of metadata (author, title, journal, volume, issue, date, etc.).  Additionally, users can find articles via an alphabetical list of authors, or top 10 lists (most popular articles, most popular authors, most cited papers).

The site has an "open" front end.  Anyone can browse and perform a complete full-text search of the PEP-Web site without logging in.  The results are presented in a bibliographic list of results, with optional search terms shown in context.  The results are the same whether you are logged in or not.  However, if you are not logged in as a subscriber, you cannot read the more than the metadata and summary of each article.  Once you are logged in, you can read the complete article within your subscription access constraints. 

At its core, the basic unit within PEP-Web is an article.  Articles are presented directly in the web browser with native text and graphics.  At the interface level articles are grouped by metadata contained within the article sources (in XML) such as journal, volume, issue, etc.  Each article viewed also offers the user an option to download a PDF equivalent, generated from the XML or the original format PDF scan from the journal.

Videos are integrated in the system as regular articles, grouped by publisher as "video journals".  Each video is fully transcribed and the full-text of the video is presented and searchable just like any other article.  In addition, the system uses Wistia behind the scenes for hosting, with a Wistia/3Play widget which permits the content of the videos to be randomly accessible by clicking anywhere within the transcript.  An open access example of an integrated video can be seen here.

PEP-Web can optionally integrate Disqus for commenting at the article level for a given journal source.  Currently, IJP-Open is the only journal source where this is used.

A Restful API was added last year to PEP-Web, permitting the development of Web Apps and Mobile Apps with alternative interfaces and means of accessing all the content of PEP-Web.  A prototype Web App called PEP-Easy was developed and is currently in use as a more mobile friendly means of accessing PEP-Web, since the current system isn't a responsive web site and doesn't fully accommodate smaller screens.  The replacement system should both be natively responsive and support the development of custom mobile and web apps.

PEP content is from sources all over the world, and thus is in multiple languages.  PEP-Web's user interface is currently English only, but a core requirement of the new system is to support user selection of the interface language.  PEP-Easy currently supports a selectable interface language.

## 3. Subscriptions and Security
PEP-Web has many individual subscribers as well as institutional subscribers.  Subscriptions are currently managed by the Psychoanalysts Database System (PaDS).  This system is not being discontinued and thus not necessarily replaced and thus one requirement may be seen as an interface between that system and the access control system of our chosen solution.

Authentication.  PEP-Web offers subscribers login via individual user-id/password, IP-based authentication, OpenAthens, and Shibboleth.  

Users are authenticated by an interaction of the methods above, and a built-in rights management system, currently "SecureCenter".  The online SecureCenter system currently provides annual and daily subscription tiers allowing access to PEP-Archive (all data except the most recent "X" years, where X is based on contractual agreements with the journals for a new issue embargo), PEP-Current (including the embargoed years, currently, only PEP administrator access), Open Access (to some articles which are free), and a separate subscription for a few special journals which require additional registration for access (e.g., IJP-Open). SecureCenter is setup to allow any single or set of journals to be the only rights to an individual's subscription, however, currently, PEP only uses the journals in groups such as PEP-Archive, PEP-Current, PEP-Special-Cases (e.g., IJP-Open).

Usage Data.  SecureCenter also collects important usage statistics for PEP and institutional/library customers.  The core of this are reports complying with the Counter Project.  PEP also provides all subscribers with interactive summary statistics in terms of articles that were most accessed or most cited in a specified period and which are the basis for the top 10 lists feature (which you can see on the home page, with more details on linked pages as shown above via links).  PEP depends on several other reports for PEP Administrators only.  One important one is a list of the top 100 authors (by publication downloads).  PEP Administrators also use reports on based on the downloads, and metadata, of IJP-Open.
## 4. Current Data Set
The current 2018 release of PEP-Web contains the complete text and illustrations of 73 premier journals in psychoanalysis, 100 classic psychoanalytic books, and the full text and editorial notes of the 24 volumes of the Standard Edition of the Complete Psychological Works of Sigmund Freud as well as the 19 volume German Freud Standard Edition Gesammelte Werke. It spans over 147.0 publication years and contains the full text of articles whose source ranges from 1871 through 2018. There are over 115 thousand articles and over 16 thousand figures and illustrations that originally resided on 2301 volumes with over 1 million printed pages.

A full list of the contents can be found [here](http://support.pep-web.org/about-the-pep-archive/pep-journals/).

## 5. Document Work flow

Books and Journals.  PEP-Web documents come into the system from the publishers and our data conversion company as XML according to our own DTD, PEP-KBD3.  We also have a substantial number of documents coming in as XML using the JATS Archive DTD, but we convert these to PEP-KBD3.  Lastly, we currently have two journals which have documents which we leave in PDF format and publish that way.

PEP-Web documents are processed in two stages once in PEP-KBD3 form.  First, local software written and controlled by PEP adds markup and metadata to the files, including marking up terms that match the special PEP-Web glossary (which is a separate "book" on PEP-Web).  Additional markup also includes adding links to the bibliographic entries...both exact matches when found and "potential matches" (heuristics).

The marked up files, still complying with PEP-KBD3 format, are uploaded to the server and the server processes the conversion to the final form, and inserts any specific links for data which is tagged with link type tags.  Style sheets and any standard formatting is also applied during the server load process.

PEP applies a standard style sheet to all documents.  However, each document is also now accompanied by a PDF file in the original printed journal format, which is offered via an optional download to subscribers, if they want to see the original.

PDFs.  PEP-Web currently has two "special" journals which use PDFs instead of full-text journals for publication.  IJP-Open is a pre-publication acceptance preview of manuscripts for psychoanalytic community comments using an embedded Disqus discussion forum for each article.  IJP-CHI is a Chinese language journal which we felt would be difficult to put through our XML process, so currently it's a PDF based process.  Both are full-text searchable, since the system allows full-text search of PDFs.  Both have a management interface that allows the journal editors to upload the PDFs and enter basic information which is written to XML for final indexing along with the PDF.  IJP-Open also allows articles to be removed, since these have not been peer reviewed or accepted for publication, so they are transient entries on the system.

In addition, we keep a PDF copy of the original article for each article in PEP-Web that subscribers can download, if they want to see the original form.  These are uploaded to the server in a parallel directory structure to the original XML structure, but the key to the match up is in the file naming, which is standardized, and uses the document's locator (key).  The system also dynamically generates a PDF copy of the PEP-Web formatted version if a user simply wants to read offline and does not need original formatting.  In both cases, a PEP-Web copyright page is added to the end of the PDF with the username, and the each page includes a shorter copyright message in the footer.

Video.  Videos arrive in various standard formats (e.g., mp4), and we upload them to Wistia and have them transcribed at 3Play.  Then the video and transcript are integrated into a standard PEP-KBD3 article with references to the IDs of the videos on Wistia and 3Play, and the online system. The transcription is inserted into the XML so that when it's indexed it's part of the full-text database.

## 6. End User Feature Summary

Our current feature set can be relatively easily seen by trying out our end user interface at pep-web.org.  I will however, briefly list core features here:

* Browsable interface
   * by Journal, Volume, Issue, Article, Publisher, Video Category
   * Alphabetic author index
   * Most cited, most popular (by viewing statistics)
   * New issue list
      * Form to let users sign up for email notification of new data added
* Context sensitive help
   * Help is linked to either our support site (where we can author) or at least provides us easy editing/authoring
* Field and full-text search of articles:
   * main search: author, title, year, source, language, article type, # times cited, # times viewed (by period)
   * quick search: simple search, free form area
      * Full-text for words or phrases (or proximity), boolean connectors
      * Match analysis (hit tree by term/clause)
      * Customizable return set (list) of articles, sorted by search rank, author, year, title, source, citation count.  
      * Return set is basically a bibliographic style list with contextual hits
* Optionally expanded to include abstract or preview
   * Exportable list
* Document view
   * Read articles
   * Watch embedded videos where available
   * Link Types:
      * intra and inter document
      * pop-up and hover links (e.g., author info, footnotes, glossary terms, translation links between Freud Standard Edition - SE and the German edition GW)
      * external web page
      * query links
   * Disqus discussion by article (for enabled journals)
   * Download generated PDF of article
   * Download original PDF of article
   * Print article
   * Highlight search matches, and provide navigation among them, e.g., Prev/Next intra-document match, Prev/Next interdocument match
* Special features
   * Institutional branding (institution logo on interface)
   * Tips
* Added Requirements
   * Responsive interface, mobile friendly (not currently implemented)
   * API to allow alternative interface development, e.g., PEP-Easy
   * Localized interface option for users (not currently implemented, except in PEP-Easy)
   * Metadata included for third-party software like Zotero
   * Limit search to one OR MORE sources
   * ...More, in a second phase or for discussion...

## Sample Data Setup
While not required to be organized exactly like this, I've used our current folder hierarchy that's used to upload to the current system.  The _PEP folders are categories of embargo/access...where PEPArchive is the base for subscribers (non-embargoed data), _PEPCurrent is embargoed data, _PEPFree is open access data, _PEPFuture is data we are working on adding to the system during the next annual update, so no-one but PEP admin can see while it's in that folder and below.  _PEPOffsite contains XML data which are only accessible for full-text search and summary display...they link to interesting articles elsewhere that we wanted to index but do not have rights to display (there are very few of these).  Folder "g" has JPEG converted copies of all the figures/images in the database (they are also available in the same folder as the XML but there they are in their original format).  _PEPSpecial is for journals or books with special requirements...currently, IJPOpen is a publisher managed journal where we provide an upload interface to them, where they fill out a form with metadata and an abstract and provide the article in PDF (which is then available for download to users viewing the abstract).

* _PEPA1
   * _PEPArchive
   * _PEPFree
   * _PEPFuture
   * _PEPSpecial
   * g
   * IJPOpen

