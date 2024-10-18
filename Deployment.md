# Heroku Pipeline

We're using a pipeline in Heroku called [`newamericadotorg`](https://dashboard.heroku.com/pipelines/d3feb357-1f40-4a07-81b2-5525b22c664b)

# Deploying to each of our servers

## Develop

Will be `na-develop` (coming soon)

## Staging

- Heroku will automatically deploy the `master` branch to staging.newamerica.org once all tests have passed in [travis](https://travis-ci.org/newamericafoundation/newamerica-cms/)
  - the [procfile](https://github.com/newamericafoundation/newamerica-cms/blob/main/Procfile) tells heroku to run `./manage.py migrate` on release
- test in staging environment

If the automatic deployment fails, you may need to connect to your Github account from Heroku and either:

- enable automatic deployment through your account, or
- trigger a manual deployment.

(See [Heroku documentation](https://devcenter.heroku.com/articles/github-integration).)

## Production

- On Heroku, in the [`newamericadotorg` pipeline](https://dashboard.heroku.com/pipelines/d3feb357-1f40-4a07-81b2-5525b22c664b), promote staging (`na-staging`) to production (`newamericadotorg`)

Check your build progress in the Heroku Dashboard:  https://dashboard.heroku.com/apps/newamericadotorg

### Deploying production via the Heroku CLI

For deploying master, the heroku origin needs to be added. Pushing to this will trigger the production deployment.

- Install [Heroku Toolbelt](https://toolbelt.heroku.com)
- Login with
`heroku login`
- Set up remote branch for production and call it "newamericadotorg"
`git remote add newamericadotorg https://git.heroku.com/newamericadotorg.git`