This is a fork of https://github.com/ckan/ckan with a few changes for the NHM's specific installation which runs at https://data.nhm.ac.uk/.

If you're working on this fork, try to keep the below list of modifications up to date.
The closer we can be to upstream CKAN the better so if we can revert any of these or merge them upstream, that'd be great!
One day maybe we'll be able to just use straight upstream without our own fork, that'd be fun.

## What have we changed?

| Path | Reason | Last checked against
| --- | --- | --- |
| ckan/authz.py | [Allow plugin-defined chained auth funcs to override core auth funcs](https://github.com/NaturalHistoryMuseum/ckan/commit/01317082b065e1d6e14b9a90f7cc4f0cb6738774) | 2.9.9 |
| ckan/public/base/javascript/modules/data-viewer.js | [Use content rather than outerHeight for setting dataviewer height](https://github.com/NaturalHistoryMuseum/ckan/commit/fa070ce6b523516a0d4834769548a51ae599e799) | 2.9.9 |
| ckan/public/base/javascript/modules/resource-reorder.js | [ARIA labels for resources](https://github.com/NaturalHistoryMuseum/ckan/commit/5a4a82cb68c14dc1a3e226bfebbf3c4d99e53c0c) | 2.9.9 |
| ckan/public/base/javascript/modules/resource-view-reorder.js | [ARIA labels for resources](https://github.com/NaturalHistoryMuseum/ckan/commit/5a4a82cb68c14dc1a3e226bfebbf3c4d99e53c0c) | 2.9.9 |
| ckan/public/base/javascript/modules/table-selectable-rows.js | [ARIA labels for checkboxes](https://github.com/NaturalHistoryMuseum/ckan/commit/cd802da5aaa434fb135b25370f23dc36a4b7f9f9) | 2.9.9 |
| ckan/public/base/javascript/notify.js | [ARIA labels for flash messages](https://github.com/NaturalHistoryMuseum/ckan/commit/c6050cb334f66c3edecf3f314679b4635ed4225e) | 2.9.9 |
| ckan/templates/group/members.html | [Add some ARIA labels for WCAG & a missing header](https://github.com/NaturalHistoryMuseum/ckan/commit/f3493e71f17c9c2c047c4c896c1c567e9b0fa5bf) | 2.9.9 |
| ckan/templates/organization/bulk_process.html | [ARIA labels for checkboxes](https://github.com/NaturalHistoryMuseum/ckan/commit/cd802da5aaa434fb135b25370f23dc36a4b7f9f9) | 2.9.9 |
| ckan/templates/organization/members.html | [Add some ARIA labels for WCAG & a missing header](https://github.com/NaturalHistoryMuseum/ckan/commit/2b02737cc958b4144db5711a6334df99c59410b5) | 2.9.9 |
| ckan/templates/user/snippets/followee_dropdown.html | [Add some ARIA labels for WCAG](https://github.com/NaturalHistoryMuseum/ckan/commit/905e35ad116260ac20b4002f25a26fe5087f660f) | 2.9.9 |
| ckanext/reclineview/theme/public/recline_view.js | [Various changes to support what we want to do with the data views](https://github.com/NaturalHistoryMuseum/ckan/commit/7680dbafa617fd50b4e0be50905621fa90a2e7bc) | 2.9.9 |
| ckanext/reclineview/theme/public/vendor/recline/recline.js | [Various changes to support what we want to do with the data views](https://github.com/NaturalHistoryMuseum/ckan/commit/9da0349603a37191ef103f67ab7d2a51f5597e7e) | 2.9.9 |
| ckanext/reclineview/theme/public/widget.recordcount.js | [Delimit main total count](https://github.com/NaturalHistoryMuseum/ckan/commit/9173a8f76e99d77ae3fb1c99296de4081bb7285c) | 2.9.9 |
| requirements.txt | [Update zope.interface version so we can use setuptools > 64](https://github.com/NaturalHistoryMuseum/ckan/commit/ff2d9628433af56aa36b0312c87e2668534fab85) (this should be updated in CKAN 2.10) | 2.9.9 |
| requirements.in | [Update zope.interface version so we can use setuptools > 64](https://github.com/NaturalHistoryMuseum/ckan/commit/ff2d9628433af56aa36b0312c87e2668534fab85) (this should be updated in CKAN 2.10) | 2.9.9 |
| requirements-setuptools.txt | [Update setuptools requirements](https://github.com/NaturalHistoryMuseum/ckan/commit/5465c8d2937ead2eccc425052414d253775e5d0e) because we can't build our extensions in editable mode with setuptools < 64 | 2.9.9 |
| ckan/model/license.py | [Update CC-by-NC licence](https://github.com/NaturalHistoryMuseum/ckan/pull/14) | 2.10.1 |
| ckan/i18n/en_GB/ckan.po (+ recompiled .mo) | [Use GB spelling of organisation](https://github.com/NaturalHistoryMuseum/ckan/pull/16) | 2.9.9



## Previous patches

| Path | Reason | Fixed in
| --- | --- | --- |
| ckan/views/api.py | [Chained actions](https://github.com/NaturalHistoryMuseum/ckan/commit/4b4ea424863a8b28cf6b8a27c8bb2f74b7395a36) [not exposing attributes](https://github.com/ckan/ckan/issues/4597) | [ckan/ckan#5873](https://github.com/ckan/ckan/pull/5873) |