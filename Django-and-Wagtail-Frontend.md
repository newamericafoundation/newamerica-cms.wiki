[What's rendered with Django](https://github.com/newamericafoundation/newamerica-cms/wiki/Frontend#whats-rendered-with-djangowagtail).

For the most part, this uses standard Django templating conventions with [wagtail](http://docs.wagtail.io/en/v2.1.1/topics/writing_templates.html#template-tags-filters), [django](https://docs.djangoproject.com/en/2.1/ref/templates/builtins/), and a few [custom](https://github.com/newamericafoundation/newamerica-cms/blob/staging/home/templatetags/utilities.py) templatetags.

## Base templates

There are handful of base templates that all pages inherit from:

* Sitewide base:  [`index.html`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/templates/index.html)
* base for all posts besides Reports: [`post_page.html`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/templates/post_page.html)
  - [css](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets/scss/pages/post)
* base for all simple pages: [`simple_page.html`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/templates/simple_page.html)
  - [css](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets/scss/pages)
* [templates for blocks](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/templates/blocks)
  - [css](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets/scss/pages/post/blocks)
* [templates for sitewide trappings](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/templates/components)
  - [css](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets/scss/components)


## Report and Program page exceptions

Reports and Program pages use React Router, they all need to serve the same template with the same data, so they fall outside of Django conventions. [url routes are defined](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/urls.py#L57-L60) to serve the correct template.
