> **newamerica-cms is Django / Wagtail based CMS that relies heavily on React/Redux for dynamic front-end pages.**

# Stack

## Infrastructure
* Heroku
* AWS
  - Route53
  - S3 buckets
  - Cloudfront

[Read the infrastructure docs](https://github.com/newamericafoundation/newamerica-cms/wiki/Infrastructure) | [Read how to deploy](https://github.com/newamericafoundation/newamerica-cms/wiki/Deployment)

---

## Backend

* Python
  - Weasyprint (for PDF generation)
  - python-docx (for Word doc parsing / importing)
  - Celery (for generating/importing in the background)
  - createsend (integration with campaign monitor)
* Django
* Wagtail CMS
* Django Rest Framework
* postgresql
* redis

[Review the Django/Wagtail Models](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference) | [Review the API Specs](https://github.com/newamericafoundation/newamerica-cms/wiki/API-spec) | [Read the Petey F docs](https://github.com/newamericafoundation/newamerica-cms/wiki/Petey-F) | [See where the bodies are buried](https://github.com/newamericafoundation/newamerica-cms/wiki/The-Bodies#backend)

### Resources
* [Django docs](https://docs.djangoproject.com/en/2.1/intro/tutorial03/) provide a good overview
* [Django rest framework](https://www.django-rest-framework.org/tutorial/quickstart/)
* [The Django Book](https://djangobook.com/)
* [Wagtail](http://docs.wagtail.io/en/v2.0/topics/writing_templates.html)

---

## Frontend
* Django templates
* React
* Redux
* React-Router
* [store.js](https://www.npmjs.com/package/store) (for client-side caching)
* webpack

[Read the frontend docs](https://github.com/newamericafoundation/newamerica-cms/wiki/Frontend) | [See where the bodies are buried](https://github.com/newamericafoundation/newamerica-cms/wiki/The-Bodies#frontend)
