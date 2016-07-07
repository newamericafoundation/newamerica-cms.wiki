# Setup Heroku
- Install [Heroku Toolbelt](https://toolbelt.heroku.com)
- Login with 
```heroku login```
- Switch to staging branch 
```git checkout staging ```
- Set up remote branch for staging and call it "na-staging" 
```git remote add na-staging https://git.heroku.com/na-staging.git```
- Set up remote branch for production and call it "na-production" 
```git remote add na-production https://git.heroku.com/na-production.git```

# Push to Staging
- Switch to staging ```git checkout staging```
- Get latest changes ```git pull``` 
- Push up to staging ```git push na-staging staging:master```

# Push to Master
- Switch to staging ```git checkout staging```
- Get latest changes and rebase ```git pull -r```
- Switch to master branch (make sure it’s remote master) ```git checkout master``` 
- Sync master branch to staging branch ```git reset —-hard origin/staging``` 
- Push up to production ```git push na-production master```

Heroku Dashboard:  https://dashboard.heroku.com/apps/na-production