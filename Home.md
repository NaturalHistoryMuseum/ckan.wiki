This is a fork of https://github.com/ckan/ckan with a few changes for the NHM's specific installation which runs at https://data.nhm.ac.uk/.

If you're working on this fork, try to keep the below list of modifications up to date.
The closer we can be to upstream CKAN the better so if we can revert any of these or merge them upstream, that'd be great!
One day maybe we'll be able to just use straight upstream without our own fork, that'd be fun.

## What have we changed?

| Path | Reason | Last checked against
| --- | --- | --- |
| ckan/authz.py | [Allow plugin-defined chained auth funcs to override core auth funcs](https://github.com/NaturalHistoryMuseum/ckan/commit/d81233cc29401e82c423dfae8d2d63a2d6695096) | 2.9.7 |
| ckan/public/base/javascript/modules/data-viewer.js | [Use content rather than outerHeight for setting dataviewer height](https://github.com/NaturalHistoryMuseum/ckan/commit/fb2a4a0c049c47476fb180a743de898e460c71e3) | 2.9.7 |
| ckan/public/base/javascript/modules/resource-reorder.js | [Add some ARIA labels for WCAG](https://github.com/NaturalHistoryMuseum/ckan/commit/a89b60fcd291bd07511b318a628ddd4468586c82) | 2.9.7 |
| ckan/public/base/javascript/modules/resource-view-reorder.js | [Add some ARIA labels for WCAG](https://github.com/NaturalHistoryMuseum/ckan/commit/a89b60fcd291bd07511b318a628ddd4468586c82) | 2.9.7 |
| ckan/public/base/javascript/modules/table-selectable-rows.js | [Add some ARIA labels for WCAG](https://github.com/NaturalHistoryMuseum/ckan/commit/bc1aa0014c0167849c135f9d4ffd960d6ad9e3ef) | 2.9.7 |
| ckan/public/base/javascript/notify.js | [Add some ARIA labels for WCAG](https://github.com/NaturalHistoryMuseum/ckan/commit/22f533116df58d8ba24319240302ade4490e76aa) | 2.9.7 |
| ckan/templates/group/members.html | [Add some ARIA labels for WCAG & a missing header](https://github.com/NaturalHistoryMuseum/ckan/commit/b62e98480e9e664be41f8e6135479fcc3f629468) | 2.9.7 |
| ckan/templates/organization/bulk_process.html | [Add some ARIA labels for WCAG](https://github.com/NaturalHistoryMuseum/ckan/commit/bc1aa0014c0167849c135f9d4ffd960d6ad9e3ef) | 2.9.7 |
| ckan/templates/organization/members.html | [Add some ARIA labels for WCAG & a missing header](https://github.com/NaturalHistoryMuseum/ckan/commit/0af956ddefa0df2ff26340119d641c3f02cb16bc) | 2.9.7 |
| ckan/templates/user/snippets/followee_dropdown.html | [Add some ARIA labels for WCAG](https://github.com/NaturalHistoryMuseum/ckan/commit/905e35ad116260ac20b4002f25a26fe5087f660f) | 2.9.7 |
| ckanext/reclineview/theme/public/recline_view.js | Various changes to support what we want to do with the data views | 2.9.7 |
| ckanext/reclineview/theme/public/vendor/recline/recline.js | Various changes to support what we want to do with the data views | 2.9.7 |


## Previous patches

| Path | Reason | Fixed in
| --- | --- | --- |
| ckan/views/api.py | [Chained actions](https://github.com/NaturalHistoryMuseum/ckan/commit/4b4ea424863a8b28cf6b8a27c8bb2f74b7395a36) [not exposing attributes](https://github.com/ckan/ckan/issues/4597) | [ckan/ckan#5873](https://github.com/ckan/ckan/pull/5873) |