Inspired by [Vincent Driessen’s git branching model](https://nvie.com/posts/a-successful-git-branching-model/), our branch setup is as follows:

`master`
- ideally would be named `production`
- what is currently in production or about to be deployed to production
- automatically deploys to [staging.newamerica.org](https://staging.newamerica.org/)

`develop`
- the primary branch for working off of
- is equivalent to Driessen's `develop`
- PRs should generally be made to this branch
- Can be reforked off of `master` as necessary

feature branches
- named with the issue number when available, and a short description, in the format `feature/00-description`
- Make PRs to develop

hotfix branches (urgent enough not to test staging before putting into production)
- as in Driessen's setup
- named `hotfix/description`

### A drawing:

```            
                           ○ develop
                          /| \
                         / |   ○ master
                        /  |   |
feature/00-description ○   |   |
                       |   |   |
                       |   |   |
                       ○   |   |
                       |   |   |
                       |   |   |
                       ○   |   |
                       |   |   |
                       |   |   |
                       ○   |   |
                         \ |   |
                           ○   |
                             \ |
                               ○
```