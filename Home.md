newamerica-cms is Django / Wagtail based CMS that relies heavily on React/Redux for dynamic front-end pages.

## Stack

### Infrastructure
* Heroku
* AWS
 - Route53
 - S3 buckets
 - Cloudfront

### Backend
* Python
  - Weasyprint (for PDF generation)
  - python-docx (for Word doc parsing / importing)
  - Celery (for generating/importing in the background)
* Django
* Wagtail CMS
  - Elasticsearch
* Django Rest Framework
* postgresql
* redis

### Frontend
* React
* Redux
* React-Router
* [store.js](https://www.npmjs.com/package/store) (for client-side caching)
* webpack

## Hybrid Frontend

In general, any static frontend pages or components are rendered using standard Django/Wagtail templating. For more dynamic pages (Publications list, Report), na-cms uses react in combination with a Django Rest Framework based api endpoint. [See API specs](https://github.com/newamericafoundation/newamerica-cms/wiki/API-spec).

### Whats rendered with Django/Wagtail

* Homepage
* Most post pages (events, articles, blogposts, books, podcast, policy papers, press releases, quote/in the news, about pages)
* Person page
* In Depths
* Conference
* Site trappings (header/menus, footer)

### Whats rendered with React

* Program/Subprogram/Project pages
* Weekly Editions/Articles
* Reports
* New America about pages (/our-story, /our-people, /our-funding, /jobs, /share-our-space, /programs)
* Publication lists (/publications, /blogs, /articles etc.)
* Mobile menu
