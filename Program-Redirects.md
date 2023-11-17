## Background

Occasionally a Subprogram will change a name or be promoted to a Program and will want to change their slug. This has happened a few times, and was solved by creating [redirect views](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/redirects.py) and [modifying urls](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/urls.py#L48-L49)

We additionally [created](https://github.com/newamericafoundation/newamerica-cms/pull/1440) a [command](https://github.com/newamericafoundation/newamerica-cms/blob/master/home/management/commands/pregenerate_redirects.py) for pregenerating redirects for an entire program. It makes redirects from the urls for the listed page and its children to themselves.

## Procedure

### Step 1: Create a redirect in the code, but don't deploy the change to production yet

See: [redirect views](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/redirects.py) and [modifying urls](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/urls.py#L48-L49)

One example of a PR doing this is [#1773](https://github.com/newamericafoundation/newamerica-cms/pull/1773/files)

### Step 2: For changing a subprogram to a program, make the new program page.

- Publish the page with password protection, and don't have it show in the menu
- Have it match everything from the old page, including featured pages and subscriptions
- Go to each person who is tagged to the subprogram and also tag them to the program
- Check for publications and events (including past events) that are tagged to the subprogram but not under it. You can see in the url where they live; any that don't have the subprogram in question in the url need to be tagged to it

### Step 3: Run the following command in the Heroku console, with the slug you want to change

The slug will be the old url, replacing `www.newamerica.org` with `/new-america`. So if the old url was `https://www.newamerica.org/old-name/` then you want to use `/new-america/old-name`, and if it was `https://www.newamerica.org/program/old-name/` then you want to use `/new-america/program/old-name`

```
django-admin pregenerate_redirects /new-america/OLD-SLUG
```

### Step 4: Change the slug in the admin (or publish the new page, if changing from subprogram to program)

For changing subprogram to program:

- Move all the pages directly under the old subprogram page to directly under the new program page. 
- Make the page not private anymore
- Select show in menus
- Run `python manage.py clear_cache` so that it will show in the menu sooner
- Unpublish the old subprogram page


### Step 5: Deploy the code change from Step 1 to production
