# Apps
- LogDNA: error logging [here](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/log_handlers.py)
- Heroku Postgres: database with nightly backups
- Heroku Redis: memory storage, used for sitewide data (top nav about pages, programs, and meta data) that is accessed often with [context_processors](https://github.com/newamericafoundation/newamerica-cms/blob/documentation/newamericadotorg/settings/context_processors.py)
- Mailgun: email service for password reset
- Heroku Scheduler: runs `python manage.py publish_scheduled_pages` every 10 minutes
- Elasticsearch: search indexing. needs a lot of love. reindex with `./manage.py update_index`. Upgrade instructions [here](https://github.com/newamericafoundation/newamerica-cms/wiki/Upgrading-Elasticsearch)
- New Relic: app performance monitoring

# Buildpacks

- Node.js: for running webpack
- Cairo: binary file, dependency for [WeasyPrint](https://github.com/newamericafoundation/newamerica-cms/wiki/PDF-Generation)
- gdkpixbug: another WeasyPrint dependency
- Python

# Config Vars

variables that set manually and not  by a Heroku app

- **AWS_ACCESS_KEY_ID**: for boto3/django-storages connection to AWS s3
- **AWS_SECRET_ACCESS_KEY**: or boto3/django-storages connection to AWS s3
- **S3_BUCKET_NAME**: name of s3 bucket to upload media content (images)
- **SECRET_KEY**: [see docs](https://docs.djangoproject.com/en/2.1/ref/settings/#std:setting-SECRET_KEY)
- **STATIC_S3_BUCKET_NAME**: name of s3 for static assets (logos, fonts, js/css)
- **STATIC_URL**: base url to use in front of /static. a cloudfront url. used in django templates and webpack to work out full url of static assets.
- **CREATESEND_API_KEY**: for use in [syncing campaign monitor lists](https://github.com/newamericafoundation/newamerica-cms/blob/staging/subscribe/campaign_monitor.py)
- **CREATESEND_CLIENTID**: same as above
- **CREATESEND_LISTID**: same as above
- **DEBUG**: not used. always false in production.
- **DJANGO_SETTINGS_MODULE**: specifies which [settings module](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/settings) to use
- **JAZZ_API_KEY**: retrieves jobs from [jazzhr api](http://www.resumatorapi.com/v1/) at [`/api/jobs/`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/api/jobs/views.py)
- **NPM_CONFIG_PRODUCTION**: set to false so npm also install devDependencies [docs](https://devcenter.heroku.com/articles/nodejs-support#package-installation)
- **RECAPTCHA_SECRET_KEY**: [https://www.google.com/recaptcha/](https://www.google.com/recaptcha/) keys for use in subscription forms and in [`/api/subscribe`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/api/subscribe/views.py)
- **RECAPTCHA_SITE_KEY**: same as above
- **WEB_CONCURRENCY**: [read the docs](https://devcenter.heroku.com/articles/python-gunicorn#basic-configuration)

# Handy Commands
- `heroku run "./manage.py shell" --app newamericadotorg`: open a shell in production environment
- `heroku run "./manage.py sync_campaign_monitor"`: should probably just add this to heroku scheduler and run every night
- `heroku pg:pull PRODUCTION_DATABASE_NAME mylocaldb --app newamericadotorg`: dump production database to local database [read the docs](https://devcenter.heroku.com/articles/heroku-postgresql#pg-push-and-pg-pull)
- `heroku pg:copy PRODUCTION_DATABASE_URL STAGING_DATABASE_NAME --app na-staging`: copies data from production database to staging. [read the docs](https://devcenter.heroku.com/articles/upgrading-heroku-postgres-databases#3-transfer-data-to-the-new-database). Use with caution.
  - After copying the database from production to staging, you may need to copy over images to the s3 staging bucket: `aws s3 sync s3://newamericadotorg/images s3://na-staging/images`
- to export lists of wagtail users:
  - run `heroku pg:psql --app YOUR-APP-HERE`
  - in the postgres shell, run `\copy public.auth_user (email, is_active) TO '/LOCAL/FILE/LOCATION.csv' CSV HEADER;`
