# Setup Heroku

For deploying master, the heroku origin needs to be added. Pushing to this will trigger the production deployment.

- Install [Heroku Toolbelt](https://toolbelt.heroku.com)
- Login with
`heroku login`
- Set up remote branch for production and call it "newamericadotorg"
`git remote add newamericadotorg https://git.heroku.com/newamericadotorg.git`

# Staging

assumes you are creating a branch call `new-feature`

- checkout `staging` locally and pull latest `git pull`
- merge with staging `git merge new-feature`
- push local `staging` branch to github `git push origin staging`
- Heroku will automatically deploy the staging branch to staging.newamerica.org once all tests have passed in [travis](https://travis-ci.org/newamericafoundation/newamerica-cms/)
  - the [procfile](https://github.com/newamericafoundation/newamerica-cms/blob/staging/Procfile) tells heroku to run `./manage.py migrate` on release
- test in staging environment

# Push to Master

- create pull request for your-new-feature to master, documenting changes
- Once the PR is approved and merged into master, switch to master locally and pull latest `git pull`. This will now contain your-new-feature.
- Push the master branch to production in Heroku `git push newamericadotorg master`

Check your build progress in the Heroku Dashboard:  https://dashboard.heroku.com/apps/newamericadotorg