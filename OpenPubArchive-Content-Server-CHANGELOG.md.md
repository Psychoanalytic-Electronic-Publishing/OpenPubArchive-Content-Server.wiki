## Running Changelog of the OPAS server Code 
(maintained at https://github.com/Psychoanalytic-Electronic-Publishing/OpenPubArchive-Content-Server/wiki/CHANGELOG.md)

**In Progress** 
- Presearch field function in progress, which returns more information than search-in-field but can be used similarly.  The idea is to build a matrix of rules where they can be evaluated against one another rather than the current hierarchical rule SmartSearch.

**Corrected SE Logo per bug report**
- Psychological was missing from the title.

**2021.0113.2.Alpha**
- Fix previous search recognition for document viewing
- Lots of rearranging of document return functionality so we can work on the XML document to improve the hit markup, THEN we convert to other formats.

**2021.0112.2.Alpha**
- add 'a' to nuisance list
- version number stays the same 2021.0112.2.Alpha
- Add removal of nuisance stop words from hits in document; add test to check

**2021.0112.1.Alpha**
- Fixed issue with Document/Abstract call related to the new DocumentID routine, namely when the DocumentID is incomplete, it needed to use the partial ID instead to bring back multiple abstracts.
- Moved the code adding the Solr return fields for abstract and full-text to search_text_qs. Search_text previously added the abstract fields via parse_to_query_spec, but that isn't always called, so in some cases, abstracts weren't being returned when they should. Since search_text calls search_text_qs, the addition of the fields to the solr return list are done there instead.

**Update opasDataLoader.py**
- OpasDataLoader change to allow the log of data updates to be placed in a configurable location. Also includes a temp exception for handling it until the variable is added to localsecrets.

**2021.0109.1.Alpha**
- Finalize and test implementation of documentID class to check and normalize document IDs. So far used only in document/document and document/abstracts endpoints.
- Remove some commented out, unused routines...left stubs though to help with redicscovery if they are needed later.
- updated copyright dates
- updated tests where move into 2021 changed data return (mostly having to do with cited within 5 year periods. All tests pass.

**2021.0108.1.Alpha**
- Finished coding of opasgenlib DocumentID class, in order to do a bit of normalization on a DocumentID (locator). Now it accepts less than 4 digits for the page number, and also for volume number, and adds a variant to the page number if needed.

**2021.0104.2.Alpha**
- Effectively removed all stop words from the docs database, except for "a", just to have one in the file, and because a is a very poor search word! Must fully reindex to be in effect.
- fixed it so most cited period is in FULL years (otherwise, 1 year period on Jan 5 means only Jan 1-5). Fixed text description of most cited period.
- Concordance paragraph limitation was set to 1, incorrectly. Changed to 10 (should cover it, but may need to expand more), and there was other code working with only the first match, which was incorrect and thus removed.
- Added new concordance tests, including one which has a list of rx's.
- Cleaned up some naming for consistency some parameter ordering for clarity and consistency.

**2021.0104.1.Alpha**
- Fix regex error in concordance code.

**2020.1230.1.Alpha**
- art_year was not in the field list in database_get_whats_new, so it was returning None, which was exposed in the client user interface in whats_new. Fixed.

**2020.1220.1.Alpha**
- Logging of Alpha X_Forwarded_For for diagnostics
- Noted that client is using parascope, but not with paratext. This is incorrect and was causing a problem stemming from variable renamng...so restored the parameter naming in parse_search_query_parameters to match endpoint names, since args can be passed in dynamically. Specifically, para_textsearch to paratext, and para_scope to parascope. 

**2020.1219.1.Alpha**
- Fixed default sort order for video listing. Note that sorting by title or art_title doesn't work, you need to sort by a string field, like title_str.

**2020.1216.2.Alpha**
- Now passing through X_Forwarded_For in PaDS /v1/Authenticate/IP/ calls as well, if it's provided by the caller to Opas

**2020.1215.1.Alpha**
- If client supplies X-Forwarded-For in header, it's passed verbatim to security system (PaDS for access checks). This permits authentication by the user's IP.

**2020.1213.1.Alpha**
- Test enhancements and additions
- More Logging improvements

**2020.1210.1.Alpha**
- Accept lists or Boolean OR of ranges for citecount and viewcount parameters, which was done to allow the faceting options to be clicked and narrow the range. This is not particularly useful in that context, but it is nice to see the faceted ranges, and for consistency, the checkbox limitation should be allowed.
- Updated bat file for core configuration schema updates to eliminate drive switching/dependence.

**2020.1209.2.Alpha**
- Changed the viewcount parameter in all routines other than mostviewed (which goes to the RDS database) to allow range syntax, like used with citecount (except the optional period names are different).

**opasDataLoader ver. 2020.12.08.1**
- forgot on last push to update version number
- fixed conf.replace_schema.bat's to stay in local folder to update schema.xml

**2020.1209.1.Alpha**
- Added exception logging and handling to pySolr query in opasAPISupportLib.documents_get_glossary_entry()

**opasDataLoader ver. 2020.12.08.1**
- Now includes articles in the updated_issues file, and includes and ID for each so they can be easily linked in the email.

**2020.1208.1.Alpha**
- Fix problem where deleting field was not error trappped properly, causing a bug/problem for the client when calling.
- Added first pass at a test file -- testSearchBooleans -- for checking boolean results logically by results.

**OpasDataLoader ver. 2020.12.08**
- Fixed art_graphic_list in schema to index=true so it can be searched. Main reason for this update.
- Start of code to produce an updated_issues file updated_issues(datetime).xml if there are updates, so an issue list can be emailed to people on the notification list. But still TODO: the file should include the individual file biblio entries, so the process on the server can easily create a file from it and a template to produce the detailed update report we get now.
Added now though so we can run a full build to update the data files for the . The update run will be quicker.for just testing the update file creation.

**2020.1203.1.Alpha**
- Fixed it so that a /Documents/Document request returns data even when the documentID provided doesn't match the search request sent in the search query parameter...previously it returned an error. But in fact, the document exists, the only problem with a non-matching search is that you will get no hits and no hit markup. Previously, this returned an error. Now, it just returns a document without hit markup.

**2020.1202.1**
- Fix search args to allow Boolean logic, where it doesn't work currently because the client is wrapping the args in proximity 
- fixed limit that was too small for the field name (recognizing it) in smartsearch
- fixed loading code in dealing with a author who has a first name only
- allow - at the start of a field name in smartsearch, for negation, e.g., -art_sourcetitlefull:* returns any doc without data in that field. There are currently two such records.
- set code to rename abstract param in search= parameter of document fetch to map to abstract_requested in parse_search_query_parameters (could have renamed abstract_requested throughout to match endpoint abstract params, but I think the shorter name is confusing in purpose, though better for the endpoints.)
- shortened result smartsearch labels, so they display better in client
- Added a new test for get document with hits with params to match the url presented by Gavant for client development, to ensure that it works.
- changed base_plus_endpoint_encoded in unittestconfig to allow a different base to be specified (optional parameter 2)

**2020.1201.2.Alpha** and **2020.1201.2.Alpha**
- multiple author smartsearch only triggered if first letter of search is uppercase
- removed more debugging/tracing print statements
- dropped pysolr from version name, not needed anymore to show diff
- Removed restriction on query length, in anticipation of client fix to sending partial requests
- Fixed issue in opasDataLoader where in an exception, an uninitialized variable was in a log statement...(uninit'd because of the exception.
- Added field to query in test suite so fulltext1 was searching body_xml just as smartsearch does by default.

**2020.1130.1**
- Fixed boolean searching in fulltext and improved it in smarttext
- booleans included in proximity sim quotes in fulltext now are executed as booleans, proximity is removed
- moved smart search functions around for most logical organization
- updated tests
- difference between smarttext and fulltext is the latter uses text and the other article body when no field is specified.


**2020.1126.1**
- Fixed query for fulltext1 to remove proximity search from boolean searches, thereby allowing those to be entered in text fields in the client
- Validated full-text input to stop sending queries to solr where user types an unbalanced brackets or parens which causes an immediate error for solr.
- TEMP: Restricted 4 character and less queries, to EXPERIMENT with the effect of stopping the client from sending searches as the user types the first four letters of words, done for the purpose of filling the refine area, usually meaningless. This doesn't solve the problem though...submitted a bug report for the client to change this behavior and instead to send only after the user has paused, typed a space, or left the field.

**2020.1125.2**
- Fixed <year and >year behavior, it was inclusive.
- Set OFFSITE journal to inactive in productbase so it would not be listed in the list of journals.  But this may need to be done in the client instead, since this may mean clients can't even get product info on that journal.

**2020.1125.1**
- Fixed length of text included in hit highlighting...it was too small, and thus results were coming back without KWIC

**2020.1124.3.Alpha.PySolr**
- First server version based on PySolr middleware rather than Solrpy.  Solrpy was giving periodic connectivity to Solr errors for unexplained reasons.

**2020.1116.3**
- Fixed logging of Search Ok params, searchQ was used twice, instead of filterQ for the second output.

**2020.1116.2**
- Added some missing fields (issue information) to Contents return
- Changed contents sort order to sort by art_id, since art_year, art_pgrg are strings and won't correctly sort single versus double digit page starts. art_id has 000 leads for precision values.

**2020.1116.1**
- Fixed omission passing offset to Solr in opasAPISupportLib metadata_get_volumes (and thus it was not working in the /v2/Metadata/Volumes/ endpoint.
- Allow return of individual videos in /v2/Metadata/Videos/ with the new "streams" query parameter set to False (note: default is True for backwards compatibility).  From PEP management's perspective, while streams were meant to emulate journals, they are not interesting from the point of the user interface.  So they prefer the individual video listings over the streams.  (I am using streams rather than video streams because otherwise, videos vs videostreams becomes confusing.)

**2020.1114.1**
- Added return of instanceCount for /v2/Metadata/Journals/, /v2/Metadata/Videos/, and /v2/Metadata/Books/ This is helpful especially in identifying split books, but the information is also useful to get article counts in each journal, and video counts in each grouping.

**2020.1112.1**
Change /v2/Documents/Glossary/{termIdentifier}/ to use fields group_name_terms for Group and term_terms for Name type loads respectively. These are copies of the fields group_name and term, but are of type text_simple rather than sring so that subwords are searched correctly (word search instead of string matching).

**2020.1110.2**
- Generalize the auth module...a bit less PaDS specific at least in naming, so another module could be substituted for a different system.

**2020.1110.1**
- Revisions to abstract return, now all derived from XML with title information there.
- Fixed XML return so that Abstract is not returned if not logged in and opasConfig.ACCESS_ABSTRACT_RESTRICTION == True
- Added tests for abstract return in different formats (XML, TEXTONLY, HTML)

**2020.1109.2**
- Fix error msg when no session id is found...coding error, string included e for exception, but there was no python exception for that case.

**2020.1109.1**
- Experimental - if ACCESS_ABSTRACT_RESTRICTION is set to True in opasConfig, abstracts are not returned unless the user is authenticated (they don't have to have document access, just be authenticated, i.e., registered). Message in ACCESS_ABSTRACT_RESTRICTED_MESSAGE returned in its place.

**2020.1108.1**
- Due to the problems seen and the need to backtrack, I removed the async directive from many of the calls which had been added in the 1104 version, to see if that is somehow causing problems in PaDS.

**2020.1104.1**
- Set more routines to async, to see if that helps or hurts performance/reliability, including the two/three initial calls having problems in vivo from a quick succession of calls -- can't replicate that in tests, only seems to happen from the client.  [So far this does seem to help!]

**2020.1101.2**
- Changed /v2/Documents/Document to record only requests that return /Documents in the Document access log (not abstract-only)

**2020.1101.1**
- Added a flexible "flag" field specialoptions to documents_document_fetch to allow return options to be tweaked during the development phase by the client, without adding endpoint parameters that have to stick around later if we no longer need them.  Use the specialoptions parameter, with an integer representing (flags) to turn on or off experimental features.
            If the feature is kept, they can be formally parameterized in a later edition.
            1 = Turn off glossary markup in documents
            2 = Return basic doclistinfo for any translations of the document (or original language) so
                they can be listed in a infocard or popup.  Note the original is returned in the list as well whenever there are
                translations.
            bitwise & these flags (full reference in opasConfig) together, e.g., 3 selects both options.  

**2020.1029.1**
- Changed opasDataUpdateStat to use ALL view records each time.  That's necessary for the first load, and it's not a big deal for other loads because there just aren't ever that many "relatively".  If it ends up being slow I can add a switch for the period to base the update on...I was considering if the update didn't occur weekly, the update based on the last week would not be sufficient.
- In the midst of change the opasDocPermissions to gather more data from PaDS for logging.  This makes the session log entries more complete. We'll need to assess whether there's a time impact of that slowing things down unnecessarily, but technically, it should need to call the server less now (except for once on first access, and for full document views, where it always asks permission.

**2020.1027.1**
- Lots of new (temporary) logging to trace permissions
- A new way of detecting non-authenticated, in Permits request, so we can stop checking PaDS more than once at each endpoint if the user is not logged in.  If they are, then it would need to check all records that aren't covered by a subscription show by the first PaDS permit request

**2020.1026.1**
- Fix error in opasSolrLoadSupport.py - xpath spec for artsub was incorrect, so art_subtitle_xml field wasn't being loaded with any data; doesn't affect functionality but would affect any smartsearch field specific search in subtitles.  To populate this field, we will need to do a reload.  So it seems a good time to include the schema change to add in the art_author_ids, derived from the XML attribute, even though they may actually not be needed (may be redundant with authors and art_authors, e.g., ("authors":["Cooper, Andrew"],"art_authors":["Cooper, Andrew"],"art_authors_ids":["Cooper, Andrew"],"art_authors_ids_str":"Cooper, Andrew"), but the only way we'll see a difference is if we record the field for later inspection of unique cases.

   - Added to docs schema:

         - `<field name="art_authors_ids" type="string_ci" indexed="true" stored="true" multiValued="true"/>`
         - `<field name="art_authors_ids_str"  type="string_ci" indexed="true" stored="true" multiValued="false"/>`
- Add new matchstr field to logs to allow additional filtering of results, in a report dependent way (matchstr defined "generically" and mapped in individual report details.
- Update api_keys (in localsecrets...via devops not in GIT)
- Added new TestReports test module to verify test reports working
- Added logging opasDocPermissions to help diagnose detect incorrect permission returns on abstracts found per Client [Issue 85](https://github.com/Psychoanalytic-Electronic-Publishing/PEP-Web-User-Interface/issues/85)
    - Added unit test for the above, which confirmed the calls were working as designed

**2020.1021.2**
- Fix bug in deprecating morethan...this should not be used, use viewcount or citecount instead.  But I had tried not to break existing code, so for the time being, I was copying morethan to the other when not None.  Except the default was 0, so it was never None.  Fixed.  Use viewcount or citecount, but until I actually deprecate, morethan will work and override the companion parameter.  Cleaned up naming.
- Fix problem in parse_to_query spec affecting advanced search (due to changes trying to stop the solrpy error that sometimes happens and I had attributed to q param not being filled in)
- Change documentListItem to return art_title instead of art_title_xml...that will get rid of the footnote numbers the client is showing.  But we'll need to watch to see if the clients are expecting XML.
- Better solr error trapping so pydantic doesn't fail return validation which throws a big uvicorn error
- Still more logging refinements.

**2020.1021.1**
- Enhanced logging further
- Work on better permit messages.

**2020.1020.3**
- Enhanced logging to help see if documents are being returned (client shows blank often).
- Work on better permission messages.

**2020.1020.2**
- Fix error in SmartSearch using the new proximity workaround where single quotes around the proximate terms was not being recognized by Solr...it requires double quotes.
- Add timing to Documents/Document/v2 to evaluate speed
- Removed passthrough of PaDS document permissions when we have failed permits--these are not good user messages.  Logged instead.
- Changed more logger calls to Debug level

**2020.1020.1**
- Removed Opas log report, since we're using cloudwatch now for log access
- Fixed crash/bug in report generation--problem simply column mismatch for header with actual view, since the views were changed to get rid of some columns. Updated columns in header; moved user-id back to front of columns in the session-log and document-view reports.  Crash was in panda library which handles CSV conversion.
- Added new report Document-View-Log in case PaDS wants it since Document-Views (now renamed Document-View-Stat) was a statistical report (counts), not a log.
- Fixed (still unused) client-id label (changed from client_id) in dict for tracking api-keys (until it seems right to do so from already-in-place table in database.)

**2020.1019.3**
- Added some logging to detect PaDS conflicts where the session shows a subscription, but PaDS turns down access for the document; separated tests and setup testing so unittest suite could test the online code as well, depending on localsecret settings.
- Forgot to change ver in main, so still shows 2020.1019.2

**2020.1019.2**
- Pydantic was rejecting saving session info to a sessioninfo model from the DB where username was None...(something that I don't understand in a Python environment and a pain with the validation of models).  In any case, I now test for it in the dict before assigning it to the model, so a validation error does not occur.  This only applies to session database records with a missing username.  I just cleaned those out of Stage...there shouldn't be any new ones, but I will watch for it.

**2020.1019.1**
- Fixed authorMast return in endpoints matching /v2/Metadata/Contents/.  This was still mapped to art_author_id and that was removed in favor of just keeping art_authors and the plain authors.  However: I am looking into restoring art_author_id in a subsequent schema update, because it's derived from the attribute art_author_id, whereas authors are derived from the XML cdata.  I'm not sure these will always agree and it will be good to be able to compare.

**2020.1018.1**
- changed defaults for parameter MoreThan for endpoints MostXXX to 0.   

**2020.1014.1**
- Changed /v2/Documents/Document parameters limit and offset, which were really being used, in overloaded fashion, as pagelimit and pageoffset, respectively.  However, when using search, if limit and offset were part of the complete query string used there, there would be unintended consequences.  So it's better to use the more specific names.
   - Fixed a bug whereby if pagelimit (was limit) were greater than the number of pages, the return would be only one page!
- v2/Documents/Document XML formatted returns were using the same HTML span hit markers that HTML return was using.  However, since the markers are unlikely to be valid in the DTD, this behavior was changed to the default markers used in Solr, opasConfig.HITMARKERSTART and opasConfig.HITMARKEREND (default to #@@@ and @@@#).  The client can then change these as needed.
- documentListItem.term and documentListItem.termCount are now populated with the number of hits marked in the FULL-TEXT document (not results returned in non-full-text returned searches). Note this is done by simply counting hitmarkers, which in solr's return, is actually greater than the number of clauses matched.
- fixed exception in xmlparse which was preventing textonly from being returned in full-text.  Note that textonly also returns hits tagged with the markers set in opasConfig
- Tested bad session-id to PaDS, get a 500 error back, so I set it up to retry once without session id. 

**2020.1013.4**
- Fixed two parameter names in parse_search_query_parameters which were changed for readability at some point...but unforunately, they can't be changed, they have to match the endpoint parameters in Search in order to use the direct mapping of the search string to the parse_search_query_parameters function, which then maps them to a solrQuery model that can be used to search. Parameter names changed back to their original names.  This was required for resubmission of the search to /v2/Documents/Document to display search hits in the full-text.
   - format_requested changed back to formatrequested
   - highlighting_max_snips changed back to highlightlimit
- Adjusted log levels to emphasize important events. Moved many of the tracing type ones to debug
- Polished up the new /Admin/LogLevel endpoint. Now returns the current level textually for checking whether change was effective
- Added new test module for the new endpoint
- Added api key as standard fare to headers in unitTestConfig
- Solrpy sometimes does not handle None's properly (I suspect) and I am seeing some errors in the log where Solr is giving a Sax error due to None (Sax is due to the query being converted by Solrpy to XML from JSON. See if removing any None's helps

**2020.1012.2**
- Added /v2/Admin/LogLevel endpoint to change logging level dynamically.  
- Added endpoint logging function with parameters allowing tracing endpoints called in the log
- Moved endpoint end timing to a shared function

**2020.1012.1**
- Moved verify_header from  opasAPISupportLib to opasDocPermissions
- Logout now deletes opasConfig.OPASSESSIONID cookie
- Reduced logging by moving some to logging.debug, and removed some print debug statements.
- included client_id in some of the messages to help identify the source
- added client 4 for use by tests
- removed defunct string_to_list function
- fixed transformation of image align to <img alt="" style="center" ... which was generating errors on PDF conversion.

**2020.1011.1**
- Restored the login functionality to the server directly, which saves the client-session in a cookie (it was removed while debugging the session issue from the client.  
- set uvicorn to log only warnings and above which should make the constant polling of api-status less of a problem (those were being sent by Elasticsearch heartbeat watchdog, and logged as all Endpoints were logged by Uvicorn in info mode, at the rate of 3 per minute which would 'push away' the real log entries, even at this lowered rate (the original was even more often).
- The session-endpoint table no longer uses a foreign key to enforce matching session ids to the session table.  It was too much of a problem for now, with the new session id management and it's not really necessary.  
- Left in the client-session debugging code though just to see how it goes over the next week

**2020.1010.1**
- Removed all v1 functionality (with apologies to PEP-Easy!)
- Fixed authorization issues caused 1) by session-id confusion for calls where no client-session was supplied leading the server to generate a new one, and 2) a problem in a new speed optimization I tried
- XSLT changes to add text based icons from font-awesome instead of graphics
- XSLT Commented out entity list reference; we'll have to see if it's necessary.  It was causing problems due to periods of unavailability of the server; I downloaded the entire set and we can set it up on AWS to load locally instead.
- Removed client-session and client-id header parameters from calls that don't need them (they can still be added to the header, but this makes it clear where they are actually used.
- Added timing to a few endpoints (e.g., Search) where the time is logged, so we can watch for decreased speed; should perhaps record in database for long term use.
- (Note): Considered making the HTML output markers call-configurable, but the current markers are nicely numbered, so it seems to be better to keep and let the client change as needed when the data is returned.  


**2020.1007.1**
- Added v2/api/status for Beanstalk Heartbeat check
- Further reduction (and debugging) of PaDS integration.  Still want to change module and call names to generalize this.
- Another pass at cleaning up tests ... had missed some
- All tests pass; checked with Postman as well.

**2020.1003.1**
   - Fixed issue [#63](../../issues/63) with sorting (Solr doesn't sort properly on tokenized--full-text indexed--fields) by updating the docs schema with string fields (custom, string_lc fields) corresponding to the desired indexed fields.  The sort templates are now defined as:
```
# specify fields for sort, the variable allows ASC and DESC to be varied during calls.
SORT_BIBLIOGRAPHIC = "art_authors_citation_str {0}, art_year {0}, art_title_str {0}"
SORT_YEAR = "art_year {0}"
SORT_AUTHOR = "art_authors_citation_str {0}"
SORT_TITLE = "art_title_str {0}"
SORT_SOURCE = "art_sourcetitlefull_str {0}"
SORT_CITATIONS = "art_cited_5 {0}"
SORT_VIEWS = "art_views_last6mos {0}"
SORT_TOC = "art_sourcetitlefull_str {0}, art_year {0}, art_iss {0}, art_pgrg {0}"
SORT_SCORE = "score {0}"
```
To use these simply specify, in the API sort field, the corresponding key name in PREDEFINED_SORTS, and an optional direction (or you'll get the default shown in the PREDEFINED_SORTS list):

e.g., `bibliographic asc`
or 
`bibliographic desc`

```
PREDEFINED_SORTS = {
    "bibliographic": (SORT_BIBLIOGRAPHIC, "asc"),
    "year":(SORT_YEAR, "desc"),
    "author":(SORT_AUTHOR, "asc"),
    "title":(SORT_TITLE, "asc"),
    "source":(SORT_SOURCE, "asc"),
    "citations":(SORT_CITATIONS, "desc"),
    "views":(SORT_VIEWS, "desc"),
    "toc":(SORT_TOC, "asc"),
    "score":(SORT_SCORE, "desc"),
    # legacy/historical naming for sorts
    "citecount":(SORT_CITATIONS, "desc"), 
    "rank":(SORT_SCORE, "desc"), 
    }
```
**2020.1001.1**
   - Removed internal authorization and user code and replaced with auth via PaDS.  Now unused tables can be removed, but haven't been removed from RDS yet.  Likely there is still some cleanup here needed.  Also: the code currently doesn't support going from a nonlogged-in user to a logged in user, with the same session code.  Instead, a new session code is assigned.

**2020.0929.2**
- Added reason info to PaDS permit call
- Update author field query inout when OR is used (which come in without parens) to add parens to handle terms (authors) with multiple words.  These need to be in parens for Solr syntax to work properly.  (This comes in with the client app filtering via facets, when multiple authors are selected).

**2020.0929.1**
- fixed bug in flexfilesystem call for images with outdated argument path instead of root
- added support for booleans in startyear query param to support client facet year ranges or'd together
- XML format requests weren't being honored due to not passing the format request to the "bottom" of the call hierarchy
- Fix to format of client-session and client-request parameters (I had used underscore last night)
- Fix to propagate highlight limit throughout, which was causing some problems in other endpoints due to the behavior of fastapi when calling an endpoint directly.

**2020.0928**
- Added highlightlimit to /v2/Database/SearchParagraphs/, @GET /v2/Database/Search/, and @POST /v2/Database/Search/.  Set it to 0 to turn off highlight returns, and to a positive number to set the number of returned items.  Otherwise, you get the default max (5)
- Fixed bug where an error in the downloads endpoint returned documentListItem records to the filename instead of throwing an error (and returning no filename).
- Changed client-session and client-id per request to check query parameters and then cookies for client-session and client-id until found (or not).  Doc still shows header for this, but it will check the others if not found.
- Fixed some new errors in constants (and tests) regarding sort field naming
- Fixed issue where latest change in the fs library for opasLoad broke image and PDF downloads!


**2020.0927**
- Changed the way sort works...
   - Use one of the "keys" in spec to specify sort
   - If a key isn't used, but the sort parameter isn't None, then assume it's a valid schema-based sort request, and pass through to Solr

```
SORT_BIBLIOGRAPHIC = "art_authors_mast {0}, art_year {0}, art_title {0}"
SORT_YEAR = "art_year {0}"
SORT_AUTHOR = "art_authors_mast {0}"
SORT_TITLE = "art_title {0}"
SORT_SOURCE = "art_sourcetitlefull {0}"
SORT_CITATIONS = "art_cited_5 {0}"
SORT_VIEWS = "art_views_last6mos {0}"
SORT_TOC = "art_sourcetitleabbr {0}, art_year {0}, art_iss {0}, art_pgrg {0}"
SORT_SCORE = "score {0}"

# Keys for above
PREDEFINED_SORTS = {
    "bibliographic": (SORT_BIBLIOGRAPHIC, "asc"),
    "year":(SORT_YEAR, "desc"),
    "author":(SORT_AUTHOR, "asc"),
    "title":(SORT_TITLE, "asc"),
    "source":(SORT_SOURCE, "asc"),
    "citations":(SORT_CITATIONS, "desc"),
    "views":(SORT_VIEWS, "desc"),
    "toc":(SORT_TOC, "asc"),
    "score":(SORT_SCORE, "desc"),
    # legacy/historical naming for sorts
    "citecount":(SORT_CITATIONS, "desc"), 
    "rank":(SORT_SCORE, "desc"), 
    }
```

**2020.0924**
- Added moreinfo parameter to status, and added new fields. 
  - Idea is to give a quick view of what's in the current database.
  - Returns journal by journal counts, and the blurb PEP adds each year concerning the data size.
- Solr schema optimizations, including removing indexing and storage from many string fields which are included via docvalues declaration anyway.
- See opasDataLoader for fixes applied to that and opasDataUpdateStat which just had a progress display change
- More cleanup of messages.

**2020.0923** 
- Added a lot of information on the Solr database load numbers to the SessionStatus endpoint, towards the point of automating what we post annually with a database update.
- **SCHEMA CHANGE**: Added a list of graphic files and counts of figures and tables, so that these may be reported as well, and these may be searched for interesting meta searches of the database.  This also means there was a change to opasDataLoader to provide this data.
- **Cleanup**
   - Removed Endpoint SearchTermList.  It's really just the same as Search (both can take a body of qtermlist) and SearchTermList just had fewer parameters to make it less cumbersome.  
   - Fixed some title and description for parameters of various endpoints.  An ongoing effort.

**2020.0921**
- Updated MostCited and MostViewed parameters for clarity
- More code and constants Cleanup
   
**2020.0920**
- New endpoint: /v2/Database/WhoCitedThis (rather than embedding a link in the returned code as the existing system does, the client can add an icon to the document title area, which calls this and will return documents..OR it could be added as a Infocard.  Need to discuss.
- Bug fixed where if highlighting wasn't requested, kwiclist was (sometimes?) filled with the entire document
- Clarified endpoint description strings 
- Changed download procedure for mostcited and most viewed to grab data from the db instead (much quicker).  But when asking for non-downloads, it still uses the Solr instance, so that other data can be requested as well, like abstract, and all typical documentListItem data.
- Deprecated solrXMLWebLoad in favor of the new AWS centric (but supporting local) programs
- Removed deprecated functions:
  - From opasCentralDB
     - authenticate_user_product_request
     - get_subscription_access

**2020.0915**
- /v2/Documents/Glossary
   - Removed extra parameters left in during 0912 code fix
   - Changed name of path parameter to be a little more generic
   - Fixed path parameter description to broaden beyond ID
   - Changed query to at least partly work around case sensitivity issue (the fields are string, and are case sensitive)
      - if the data in the field is all uppercase, or lowercase, you can enter any case and it will match
      - if the data in the field is mixed case, you need to use the exact same case.

**2020.0913**
- Removing unused imports and commented code
- Cleaning up and moving more error messages to errorMessages

**2020.0912**
- Added a parameter to select the semantics of the term-id - it can be ID, name or group (group name).
- updated the routine to check via the new authorization calls
- allowing for limited return if not authorized, added xslt with matching class in output for formatting like the main return
- Grab the front glossary TOC document from the docs core before going for the details in the glossary core.

**2020.0909**
- New Endpoint /v2/Documents/Concordance to request a concording paragraph (currently limited to SE and GW).  Whereas it could be done through search, this method is schema independent (at least you don't need to know the field name)
- Language linking attr in GW/SE have been added to the XSLT with `data-` prefixed so they are included in the HTML as well as the XML
- Fixed newly introduced bug in status related to admin vs client-session checking.
   - Fixed error messages in status endpoint

**2020.0908**
- Tightened up SmartSearch on the Title match rule; still needs tuning but now it won't supercede phrase search
- Reports - Added a download option; fixed some errors
- Added client-id and client-session to all applicable (most) endpoints, mainly to document the usage (they were accepted before simply by looking at requests).

**2020.0903**
- Harmonized all limit defaults to the DEFAULT_LIMIT values I had set up in opasConfig (but had not filled in for all of the relevant endpoints throughout the code)
- Set up a few "no limit" options per request: For MostCited, MostViewed if download is selected, and you leave limit at the default, there's no limit.
- Fixed glossary endpoint POST version number, which was v3
- Added similarcount parameter to /Documents/Document endpoint to allow return of similar documents data for a document retrieval

**2020.0901** - Added CSV download for /Database/MostCited and /Database/MostViewed endpoints 
- requirements.txt update to include new library additions, pandas and its dependencies numpy and pytz
- docker-compose file to load Solr set to increase JVM memory to 1GB
- Misc clean up
   - some inconsistencies in header variable dash vs underscore naming fixed.  All header variables now use - now, including x_api_authorize, which is now x-api-authorize (as of this build). [ETA: IMPORTANT NOTE: AWS Beanstalk removes header variables with _ so absolutely not for future use!]
   - some literal strings in endpoints moved to opasConfig.
   - Solr subdocuments present a problem for multifield paragraph-level search (as discussed in the issues).  Prepped schema for doing multifield search at artLevel1 rather than subdocuments artLevel2).  To use multifield paragraph level search currently, if the fields are to be ANDed (or works), the OPAS server code rather than Solr would need to do the intersection of the two search results. Added the parent doc_id art_doc_id to the schema so that this is indeed possible to do later on.
     - subdocuments are still currently used when query parameter paratext is used; this is the most accurate way to search within paragraphs if you don't need to do ANDs between fields, which Solr syntax can't handle in the query.  Ands work within the same field of course.  For qtermlists, artlevel2 is still the way to do paralevel search, but again, don't AND different fields using the Connector.  If you need to search multiple fields at the paragraph level, use the artlevel1 simulated approach, using proximity search distance of 25.    
     - Note that the subdocuments are also still useful for GW/SE concordance mapping since the paragraphs can be recalled by the language ID lgid.

**2020.0831** - Fixed load of GW and SE type labels
- Solr Schema changes
  - Added _syn copyfields for art_level:1 zones thesaurus matching, e.g., dreams_xml
  - Added (back) body_xml field for art_level:1 based simulated paragraph level search using proximity
  - Added para_art_id to subdocuments, to allow the server to grab the parent document information manually, though it doesn't do that currently.

**2020.0829** - Added sourcename (source title) parameter to metadata information endpoints for source information per client app dev request
- Misc
   - Removed most of the v1 deprecated endpoints, particularly when they were just decorators for the v2 endpoint equivalent
     - Removed related v1 tests
   - Cleaned up docstrings (fix some doctests which had missed name changes)
   - Normalize input values for journal, book and videostream in get_sources to fix input as journals, books etc.
   - Raise the default return limit for CONTENTS and METADATA lists to 200

**2020.0828** - Clean up
- Clean up docstrings (fix some examples and apply markdown where needed
- Add a few tests for error input
- Tweak tests for PaDS permissions
- Change default return of pads_login to return what it returns, even in case of error (rather than False)

**2020.0827** - PaDS optimization update + Address need to update view data in Solr daily
 - Added independent program (updateSolrViewData) to update Solr view data so this data can be updated automatically every day via a CRON job.
 - Added subscription rights check for Archive and Current in PaDS to speed up checking when a subscription is valid.
 - Misc:
    - Trapped parameter error when the sourcecode specification is not complete and updated parameter description to emphasize FULL.
    - Adjusted case of query parameter sourcecode in endpoint /v2/metadata_books to lower case for consistency with other query parameters.

**2020.0826** - Testing and resolving issues with new endpoints (and updates to counts where they can change with data  in tests).
 - Renamed id column with user id as global_uid in views to cover any sort of user id from the authentication system (still should be unique)
 - fixed problem where dates with dashes weren't accepted (system just removes dashes from input)

**2020.0825** - Adding new endpoint for querying the activity log, which is  represented in the RDS table (view) vw_reports_session_activity.  The two reports available so far: 

**2020.0824** - Added more error trapping to catch errors occurring in the interaction between PEP-Easy and OPAS.  Caught a few places where, under some input conditions, values needed were not being set.  Still have one problem, but it's in PEP-Easy, where the URL asking for a document produces a 404 error, having to do with the ?search= parameter which provides the information about the prior search so the highlights

**2020.0823** - Implemented CRUD code for new ClientConfiguration endpoints. Built tests.
           
- Note: despite using client_id as header variable, the actual variable should be client-id.
- Fixed an error trapping bug in MostCited where an error occurs, and e.reason is None, which caused it's own error.

**2020.0821** - Error trapping work.  TermCounts now checks the field against the schema to see that
          it exists, and gives an exception if not.
		  
    Example:
       GET /v2/Database/TermCounts/?termlist=mother&termfield=textme HTTP/1.1" 400 Bad Request

**2020.0820** - Finished draft implementation of access checks with PaDS.  

- This now checks for all returned *documentListItem* data in a search; the goal is to allow the client to know in advance what items the user can view in full-text.
           
- For endpoints that return *documentListItems* (search based), and where indicated, if the caller requests a limit above the server setting for *opasConfig.MAX_LIMIT_SETTING_FOR_ACCESS_INFO_RETURN* (default = 100)  individual document permissions in the return set will not be checked  or returned in the document item records.  
	- This will speed up cases where  a large number of records are retrieved, for example, to build a summary table of most cited or most viewed articles.  If the request would return full-text however, the document access settings are always checked and *accessLimited* fields  will be included in the return set.

**2020.0819** - Added Administrative Global config settings endpoints for the client app
           
- Fixed mostcited and mostviewed endpoints, which were not updated to the search_text_qs  calls and were not incorporating all the parameters (noteably text)
- Updated calls to solr to route Documents and Abstracts directly through the newer search_text_qs call.  
- prep_document_download still calls Solr directly for now.Fixed full document hits in context, which were missing because it's necessary to increase the hl.fragment size when looking to pull up HIC for the document...and that parameter wasn't getting set correctly in the changeover.

**2020.0818** - Header values now accepted:
- apimode = debug (adds extra data for diagnostic purposes)
- client-session - Session ID from client, e.g., as received by PaDS
	- For now at least, you can still use the regular login method if your account is on the server.
			client-id in the header is the API client ID, e.g., 1 for pep-easy, 2 for the new pep-web,
			3 for pads directly.  The api_client_key is now tied to client-id (client_id in Python)
			which for now, is in localsecrets rather than the DB
- AdvancedSearch updates
    - core is now supported.
    - returnFieldSet added to solrQuerySpec.
    - returnfields in AdvancedSearch is based on the returnFieldSet
	      - it can be DEFAULT, TOC, META or None (sets as Default) 

**2020.0817** - Create new endpoint for term search
-  Change endpoints with bodies to POST
-  Remove *termlist* from main v2 search endpoints (eliminating the "body" issue for them)

**2020.0814** - Abstract return only when requested in search, and no longer fills in the document field with the
abstract, that was a convenience so apps could ignore abstract, but adds lots of data.

- There was an error, so if the document was *accesslimited*, abstract always was returned,
even if not requested in the search.)
- XML return of the abstract is now supported in search, and a field is added to allow that.
- The XML is a fragment...you can add your own front matter with the *documentInfoXML* field which is currently always returned. Very easy to turn that and the abstract into a *pepkbd3* compliant document with the returned data, and I think it's better to give the client the choice here.  (Also added to the new SmartSearch endpoint.)

**2020.0811** - Was using the PEPlib library just for locator recognition, but that was a lot of code baggage for so little, so did it in a different but even more effective way: rather than using the extensive patterns there for PEP recognition,  looks up the correctly formatted locator in the Solr index to ensure it's really a PEP locator.

**2020.0810** - Metadata volumes now uses a Solr pivot rather than the relational DB (rDB) tables.  This ensures
the data returned is in sync with the actual database (since deletions can be done in the Solr db
 don't propagate to the rDB, they can be out of sync.)

- SolrLoad now adds the source year to the biblio record table; this means the join with the articles
table isn't necessary to build the citation counts by interval.  However, the joined views are
significantly faster than the single table grouping views, so the predefined views for
vw_stat_cited_in_last_5_years, vw_stat_cited_in_last_10_years, and vw_stat_cited_in_last_20_years
still use the articles table anyway.  Note this only affects solr db loads in either case since the
query data for citations is kept in the solr docs core.

**2020.0805** - Adjustments to restrict return data for offsite articles, since those aren't allowed
to display text, and the change on 08/04 to the way they're loaded in solrxmlload now treats
them (mostly) as regular articles so they may be searched.

- Mapped search_text to search_text_qs eliminating the redundant functionality
that was due to the "evolution" in the code.
	- (search_text is parameterized, and search_text_qs uses a querySpec).

**2020.0802** - Smartsearch module candidate in place.  Passes tests, but needs user stress testing.  Likely not robust in that way.

**2020.0721** - Changed several instances of calls to Logging to module level Logger (misuse of library)

- Try a new smartsearch approach - lookup in Solr to determine
word semantics.

**2020.0718** - Initial implementation of smarttext parameter and smartsearch module

**2020.0714** - Preliminary new AWS alpha...passes all tests, but need to go through the list of scheduled
updates before finalizing.  Still, checking it in to Github.
- fix bug in mostviews, lastcalyear is 0, not 5 (now both)

**2020.0709** - Added facet return info to document and abstract return, to allow term clouds for
the current document.

**2020.0705** - Inline documentation updates

**2020.0702** - Get MoreLikeThis changed completely.  
- Now all you have to do, in more calls, is set similarcount > 0 and similarDocs will be included in the similarityMatch field of the results.
- Also, changed *getAbstract* code to use search_text, so you can now get MoreLikeThis for
an abstract when retrieving it.

**2020.0611** - Optimizing code...example: checking for file_classification when search_text and search_text_qs do it for you and return  only the abstract anyway.
           
- Tested masterPEPWebDocsSchema changes by regenerating local Solr database.
- Note: art_lang is now a string, not a list.  Temporary code injected to handle online case where solr database is not
yet in sync.

**2020.0611** - Added opas_version to status return.  Lucene version moved to non-admin return.

- Changed most_viewed to use new Solr data instead of database.
```
           #  Note: field names now changed to solr std:
           #
           # downloads_lastweek                art_views_lastweek
           # downloads_lastmonth               art_views_last1mos
           # downloads_last6months             art_views_last6mos
           # downloads_last12months            art_views_last12mos
           # downloads_lastcalyear             art_views_lastcalyear
```
- Switching most (if not all) calls from search_text to search_text_qs which uses solrQuerySpec as the input model rather than parameters.  Note it's important for hl_fragsize to be set properly!
           
- Removed need to enter old password to change password--this is admin only function (and for 'stage' really)

**2020.0610** - Reconsidering child method for paras; slight advantage in search for long paras; very big complications for general querying though.  May not be worth it.  Reading in para context elements at top level.  For testing, we'll offer both methods of search.        
 
- Added abstract parameter to search endpoints, to request that abstracts are returned with
results.  Prior to this, you had to do a documents/abstract call to get the abstract for any
doc.

**2020.0609** - Working on Problems with the way termlist query is implemented handling mixed level query

**2020.0608** - Fix passthrough of requested document format (was being ignored)

- Added case insensitivity to format (though must all be same case, not mixed)

**2020.0604** - fixes to extended because returnfields was moved to solrqueryspec.

- constrained extended core selection to predefined cores in opasconfig (dev in progress)
faceting mincount added and defaulted to 1

**2020.0602** - fixes to v1 endpoints to work properly with the current alpha of PEP-Easy

- (added back in datetype, and handled special before case)
- Set search_analysis_v1 to return term list, making it a requirement that
any v1 UI would need a change, but that really only means PEP-Easy, which has
been adjusted in other ways anyway.

**2020.0601** - Added art_views_* to stat field returned in documentListItems (and of course to the standard list of fields 
returned by Solr for all but ExtendedSearch).

**2020.0530** - Fix to format of datetimechar in api_docviews.  Pysql was complaining about the utc format I was saving.

- Abstract views are no longer logged as docviews since we don't count them and they add a lot of rows to the table.
- Finished implementing PDFOriginal download feature (was not fully built).  Tested, working ok.
- TestDownload succeeds, must run the full test since test_1 ... depends on test_0_login.
- In the process of uploading full set to S3.

**2020.0527** - Added AdvancedQuery methods to specify SolrQuerySpec to API as a Request Body Parameter, and allow 
the individual query parameters to the arguments in SolrQuerySpec.  I thought this might be useful
to do in the other calls, but really, the other calls take the query parameters and build the
SolrQuerySpec for the caller; SolrQuerySpec is more for entering the primary Solr Query and Filter specs
directly.

**2020.0506** - Added some additional types to document item return (and models) that I had assumed would be ok for clients to get from the XML or Sourceinfo, but in fact, for producing a list of results, that could be desirable to have
in the document info returned at the article level.

- Also: Starting to add parameter checks.  I decided it's beneficial
for the server to return an error rather than 0 results if one of the parameters
is not specified correctly.
- Along with that, added norm_val which will allow some parameters to be
shortened to the minimum unique letters, for example, journals, books videos
as j, b, v.  The advantage is that if the mininum is met, the client could
get the rest of the letters wrong, and it will work.
- Added testing for the above.
- Still more of the above to do.

**2020.0505** - Cleaning up parameters, and starting to work on normalization and documentation
- Moved opasConfig.py to config folder from libs.  Makes more sense.

**2020.0504** Added core to the new endpoint WordWheel and updated documentation for it
- Settings for cores moved to config_cores, currently in under lib/configLib
-   perhaps this would be good to get into the config folder (some trouble trying)

**2020.0503** Found error when issuing meta call for sources when pepcode was missing for a book
in the api_productbase table.  
- Fixed it (and missing data for IPL) and created a test
test_8b2_meta_all_sources to check all the source codes.
- Also: documentID wasn't being filled in due to error in the dict lookup.  Fixed.

**2020.0502** Added endpoint WordWheel and supporting function in opasAPISupportLib to collect
a termlist from specified field.  Uses solr.SearchHandler(solr_docs, "/terms")

**2020.0430** Added a sort clause to the database query behind the metadata/volume return so
the data comes back better organized.
           - Fixed it so metadata/sourcetype/sourcecode gets everything if you use * for each

**2020.0423** Changed excerpting in SolrXMLPEPWebLoad to remove words in the trailing sentence 
of the excerpt to the preceding punctuation mark. Excluding ", which does mean 
sometimes there's an unclosed quote at the end of a sentence ending in .", but
the alternative was worse, since it left fragments where the quote wasn't at the
end of the sentence.

The limits which determine excerpt size can be configured in OpasConfig.
```
MIN_EXCERPT_CHARS = 480
MAX_EXCERPT_CHARS = 2000
MAX_EXCERPT_PARAS = 10
```
Min means it will even go past a pb if there are less chars than 480.

**2020.0419**  Fixed endpoint function names to match endpoints (easier to find when programming) 
- Added endpoint summary to replace what the descriptive function names were doing
- A few bug fixes.
- Added facet return in responseInfo if facefields specified in endpoint params 
             or SolrQuery input.

**2020.0418**  More fixes to parse_search_query_parameters() regarding sort and a solr query param which was offset=0 rather than start=offset in database_get_whats_new()

**2020.0417**  Added API_KEY code, only applied to documentation functions now, and mainly as an example, since docs is not marked as protected right now.

- BasicLogin is now working.  Extracted common setup after login code
to login_setup_user_session, so next it can be moved to other login endpoints.

**2020.0408**  Changes to fix bug and complete implementation (it wasn't fully implemented).
- Added endpoint for openAPI (will add key next)
- All tests pass (though need more tests!)

**2020.0401**  In opasAPISupportLib.py lib: 

- Set it so user-agent is optional in session settings, in case client doesn't supply 
it (as PaDS didn't)

**2020.0330**   Updates to endpoint documentation headers for live documentation

            /v2/Database/TermCounts

**2020.0325**   Removed deprecated response_model_skip_defaults and replaced with 
            response_model_exclude_unset per FastAPI change to be consistent with
            pydantic

**2020.0318**   Add new endpoints which may be temporary convenience functions because
            we will be moving authentication and authorization to another separate
            API server (e.g., PaDS).  But these will allow me to more easily manage 
            subscriptions in the meanwhile.

            Added:
                /v2/Admin/ChangeUserPassword/
                /v2/Admin/SubscribeUser/
				
- Tested database with RDS/MySQL and it's working as configured.

**2020.0314**   Removed journal paran min length of 2, since sometimes it's empty!

**2020.0313**   Updated schemaMap.py to include p_bib for biblios

### Alpha       Released as Alpha3

**2020.0311.1** Setup html conversion to substutute current server domain + api call
            for image src.  Changed xslt file as well.            

**2020.0222.1** Fix for PDF downloads, document declaration was causing errors and .
utf char conversions which caused errors.
            
- Also added running head and copyright notice.        
- Still needs css formatting applied and banner if
            we want it (path issue right now)

**2020.0215.1** Partial fix for nested pb in files, like Bion, W. R. (1962).  Those were showing complete data when an excerpt (it has no abstract) was being generated.
            
- solved by an excerpting XSLT file which gets rid of the p tags and all other tags other than the pb, then translates to html.
            
	- But this translation needs a lot more work due to lack of formatting (and perhaps more.)            

**2020.0114.1** Fixed problem with Documents/Documents on a secondary request, added check there with embargo and authentication info.

**2020.0113.1** Changed timestamp to file_last_modified in get_what's new so it's not just when the file is uploaded, but rather when it's edited (processed)
            
			updated endpoint documentation

            Added code to search_text so (abstract_xml, summaries_xml, and text_xml) are only returned when abstract_requested is set, and only text_xml from
            that set is returned when just full_text_requested is set in the call to search_text.
            
			Added parameters to most downloaded to meet PEP-Web like functionality for filtering.  Note that you can't do most downloaded with Solr data, only
            with the mySQL recording of downloads.
            

**2020.0112.1** Added Glossary search convenience function
            
			Finished endpoint constant names
            
			Changed query parameters journal to sourcecode for v2 endpoints
            
			Added sourcetype to endpoints.  An easier way to specify all books, videos, or journals.  Was already in database.

**2020.0111.1** Endpoint parameter documentation changed to 'constant' names from opasConfig

**2020.0108.1** - Fixed accesslimited return values, and optimized columns in search_text by adding a param for requesting full-text or abstracts.  When abstracts aren't needed, neither is full-text.  Saves a lot of time when returning 25 or more search results!
             
	- TODO: What to do about the new multiple "routes" and complex query generation for marking hits in a document?                    
		- Option 1: Allow those routes in the Doc routine so it's just up to the client to send whatever back.  That's essentially what's currently done via the Search URL param.  The client has the record of what was sent.

**2020.0107.1** - Reorganized the schema and models for clarity. Still thinking about renaming all the art_ prefixed schema elements to doc_.
- Fixed interaction with PEP-Easy by properly filling out the accesslimited model attributes
               
- Added p_ to all parent_tag names because the marking engine was picking up those names from the query
and marking them when found in text.  So for example Doc is not a good name anymore.  Prefixed all
with p_ and that shouldn't match anywhere
               
- Although the original goal was to implement the v1 API, that tied my hands and made the code less
manageable in the long run.  So I decided to remmove any V1 API feature (endpoint or parameter) that wasn't used by PEPEasy,
               
- I have kept some unused endpoints though because I think they have vakue in v2.
               
- To make it clear to the vendors bidding on the Client project what the "best/future" API is, I created
a v2 for every v1 endpoint, and other than leaving v1 endpoints in a v1 category, all the other endpoint
groups now refer to v2.
               
- Added preliminary functions to allow friendly names for parent tags.  The API converts them to the p_ equivalent
  and converts the p_ equiv. back to friendly names for query analysis display.  This also allows
  multiple names to be substituted for a friendly name.  For example:
  doc is now translated to a group of three tags (the doc is everything but the references.
  Here's the current list:
```
                     "doc" : "(p_body OR p_summaries OR p_appxs)",
                     "headings": "(p_heading)",
                     "quotes": "(p_quote)",
                     "dreams": "(p_dream)",
                     "poems": "(p_poem)",
                     "notes": "(p_note)",
                     "dialogs": "(p_dialog)",
                     "panels": "(p_panel)",
                     "captions": "(p_captions)",
                     "biblios": "(p_bib)",
                     "appendixes": "(p_appxs)",
                     "summaries": "(p_summaries)",
```
			It's not certain yet, whether we can keep this feature.

**2020.0103.1** - fixed session_id cookie for non-logged in users
              
- Added experimental body parameter to allow field level specification of query.  Not sure
that will work out because the url parameter search is needed to communicate the last query to doc retrieval with
hits marked (the server repeats the search)

**2019.1231.1** - Fixed journal logo case of logo suffix to Logo to match files in xslt file.  Also, there was a .logo where sent back to the client which is wrong.

- added db url for admins in status
			   
- fixes to query analysis and terms
			   
- fixes to solrXMLPEPWebLoad programs to allow tunneling for remote SQL server (or Bitnami SQL install)

**2019.1229.1** - Tested and corrected termcounts endpoint.
- Updated status to give more server info for the admin.

**2019.1227.1** - Image config S3 work for the production system.

**2019.1222.1** - Added v2 endpoints:
               
- termcount endpoint
               
- advancedsearch
			   
- search (replaced v1 search with more minimal one matching pepEasy requirements)
               
- update v2 search as a more general (and yet more optimized search)

**2019.1221.1** - pepwebdocs Schema optimization pass 2.  Needs a pass 3!

**2019.1220.1** - pepwebdocs Schema added nested documents, supporting schema changes.

**2019.1214.1** - Added experimental "prefix switches" to opasQueryHelper to allow proximity selection via "p>" (or now just "p " at the beginning of string.

**2019.1213.1** - Added S3 access via s3fs library - working well for images.  Downloads still needs work because
               while it downloads, it doesn't trigger browser to download to user's choice of locations.

**2019.1207.1** - Search analysis reenabled and being tested...may be problems from pepeasy

**2019.1205.1** - Added opasQueryHelper with QueryTextToSolr to parse form text query fields and translate to Solr syntax

**2019.1204.3** - modified cors to use regex opion. Define regex in localsecrets CORS_REGEX

**2019.1204.1** - modified cors origin list to try *. instead of just . origins [didn't work]

**2019.1203.1** - authentication parameter default (None) error slipped in!  But important, it blocked abstracts showing.

**2019.1202.2** - Fixed text_server_ver return

**2019.1202.1** - Fixed password encoding for create user. Parameterized some settings.
              
- Tuned mostcited to retrieve fewer records which is what was making it slow.
           
- Continued working on term search fixes...not done! #TODO

**2019-1128.1** - Added SSH support to allow communicating with AWS mySQL offsite.

**2019.1130.1** - Updated FastAPI/Starlette/Pydantic.  Removed EmailStr import which was just there to prevent warnings on older versions.
                - Added additional fields, some admin only, to get_server_status (now shows versions)
           
**2019.1019.1** - This and the other modules have now been (mostly) converted from camelCase to snake_case
for the sake of other Python programmers using the source.  This does lead to some consistency issues, because you do end up with a mix of camelCase given the API and some libraries using it.  I'm not a big fan of snake_case but trying to do it in the most consistent way possible :)

**2019.0904.1** - Started conversion to snake_case...

**2019.0816.1** - Figured out that I need to return the same model in case of error. 
               Responseinfo has errors which is a struct with error messages.
               Setting resp.status_code returns the error code.
 
               EXAMPLE in get_the_author_index_entries_for_matching_author_names
                       Returns the error correctly when Solr is not running.
                       USE THAT AS A TEMPLATE.

               TODO: This now needs to be done to each end point.

**2019.0617.4** - Changed functions under decorators to snake case since the auto doc uses those as sentences!

**2019.0617.1** - First version with 6 endpoints, 5 set up for Pydantic and one not yet converted - nrs
