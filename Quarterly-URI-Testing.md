### Background

On a quarterly basis, we perform URI link-checking to ensure the data in the Geoportal stays current.  Each record or document in the Geoportal can contain multiple URIs: for metadata representations, for object downloads, for IIIF tiles, etc.  Currently, ~5000 docs contain roughly ~15,000 URIs.

### Process

Check prior states
`RAILS_ENV=production bundle exec rake geoportal:uri_states`

`initialized - 0`
`queued - 0`
`processing - 0`
`succeeded - 31832`
`failed - 293`

Purge URIs

`RAILS_ENV=production bundle exec rake geoportal:uri_purge`

Process ALL URIs

`RAILS_ENV=production bundle exec rake geoportal:uri_process_all`

Check run states

`RAILS_ENV=production bundle exec rake geoportal:uri_states`

`initialized - 0`
`queued - 0`
`processing - 0`
`succeeded - 35896`
`failed - 754`

Re-run incomplete states

`RAILS_ENV=production bundle exec rake geoportal:uri_queue_incomplete_states`

Check that all background jobs have completed. When enqueued is 0 everything has processed.

`RAILS_ENV=production bundle exec rake geoportal:sidekiq_stats`

Final run states
`RAILS_ENV=production bundle exec rake geoportal:uri_states`

`initialized - 0`
`queued - 0`
`processing - 0`
`succeeded - 35913`
`failed - 737`

Produce report

`RAILS_ENV=production bundle exec rake geoportal:uri_report`

Download at something like:
http://geo.btaa.org/2018-08-22_09-57-37.uri_report.csv

### Import results to Google Spreadsheet

At the completion of the task, you'll have a "results.csv" file containing ~15,000 URIs and their result status.  Each time I create a new Google Spreadsheet, and import this csv file, to share the data with the BTAA Geoportal folk.

They prefer to see the results in a pivot table.  Here are past example spreadsheets to see:

* [August 2017](https://docs.google.com/spreadsheets/d/1NvgPicKVbQqUhKOAAcH4E72ICUuDLpjaCgicRfp-dCw/edit?usp=sharing)
* [March 2017](https://docs.google.com/spreadsheets/d/1MmcYqaGW25DiOiW2QD_tWU0oyvfdXUs1nLvJURR-wQc/edit?usp=sharing)
* [December 2016](https://docs.google.com/spreadsheets/d/1PJJehjpgtWX3hLlrWL6Am7xZx45dwXg8erDCZwOrjiw/edit?usp=sharing)
