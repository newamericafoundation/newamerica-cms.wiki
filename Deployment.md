# Setup Heroku

- Install [Heroku Toolbelt](https://toolbelt.heroku.com)
- Login with
`heroku login`
- Switch to staging branch
`git checkout staging `
- Set up remote branch for staging and call it "na-staging"
`git remote add na-staging https://git.heroku.com/na-staging.git`
- Set up remote branch for production and call it "newamericadotorg"
`git remote add newamericadotorg https://git.heroku.com/newamericadotorg.git`

# Staging

assumes you are creating a branch call `new-feature`

- checkout `staging` locally and pull latest `git pull`
- merge with staging `git merge new-feature`
- push local `staging` branch to github `git push origin staging`
- check that all tests have passed in [travis](https://travis-ci.org/newamericafoundation/newamerica-cms/)
- Push up to staging `git push na-staging staging:master`
  - [procfile](https://github.com/newamericafoundation/newamerica-cms/blob/staging/Procfile) tells heroku to run `./manage.py migrate` on release
- test in staging environment

# Push to Master

- create pull request from staging to master, documenting changes
- switch to master locally and pull latest `git pull`
- Push up to production `git push newamericadotorg master`


Heroku Dashboard:  https://dashboard.heroku.com/apps/newamericadotorg
