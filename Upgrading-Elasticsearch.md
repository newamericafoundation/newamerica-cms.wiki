To upgrade Elasticsearch on the server, you must remove the addon and then re-create it at a different version. Then, the data must be re-indexed. Search will be down on the site while you do this.

For the following commands, `na-develop` should be replaced with the appropriate app name and `7` should be replaced with the relevant version number. Note that you can only specify the major version number.


1. Destroy the current searchbox addon and create a new on in the correct version.
   
   ```
   heroku addons:destroy searchbox --app na-develop
   heroku addons:create searchbox --es_version=7 --app na-develop
   ```

2. Then, reindex the data:
   
   ```
   heroku run python manage.py update_index --app na-develop
   ```