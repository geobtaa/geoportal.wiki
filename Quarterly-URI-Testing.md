### Background

On a quarterly basis, we perform URI link-checking to ensure the data in the Geoportal stays current.  Each record or document in the Geoportal can contain multiple URIs: for metadata representations, for object downloads, for IIIF tiles, etc.  Currently, ~5000 docs contain roughly ~15,000 URIs.

### Prepare

To prepare for the URI checking, run a query against the production solr instance to obtain a list of URIs to check.

`https://geo.btaa.org/solr/blacklightcore/select?q=*%3A*&wt=json&indent=true&fl=uuid,dct_references_s,dct_provenance_s,dc_title_s&rows=10000`

Make sure the rows param value is high enough to retrieve all of the docs in the index.  Download the results of this query -- the entire thing -- and save the file within your local development copy of the geoportal.  It should be saved within the Rails.root, under the tmp directory like this:

`~/Users/<you>/Rails/geoportal/tmp/uris/uris.json`

If you have them, remove any old "results.csv" files.

### Run rake task

From the project's root directory, run the rake task:

`bundle exec rake geoportal:test_uris`

Run this overnight, as it it will take 3-4 hours to crawl all the URIs in the project.

### Import results to Google Spreadsheet

At the completion of the task, you'll have a "results.csv" file containing ~15,000 URIs and their result status.  Each time I create a new Google Spreadsheet, and import this csv file, to share the data with the BTAA Geoportal folk.

They prefer to see the results in a pivot table.  Here are past example spreadsheets to see:

* [August 2017](https://docs.google.com/spreadsheets/d/1NvgPicKVbQqUhKOAAcH4E72ICUuDLpjaCgicRfp-dCw/edit?usp=sharing)
* [March 2017](https://docs.google.com/spreadsheets/d/1MmcYqaGW25DiOiW2QD_tWU0oyvfdXUs1nLvJURR-wQc/edit?usp=sharing)
* [December 2016](https://docs.google.com/spreadsheets/d/1PJJehjpgtWX3hLlrWL6Am7xZx45dwXg8erDCZwOrjiw/edit?usp=sharing)
