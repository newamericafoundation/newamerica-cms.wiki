## Background

Occasionally a Subprogram will change a name or be promoted to a Program and will want to change their slug. This has happened a few times, and was solved by creating [redirect views](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/redirects.py) and [modifying urls](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/urls.py#L48-L49)

We additionally [created](https://github.com/newamericafoundation/newamerica-cms/pull/1440) a [command](https://github.com/newamericafoundation/newamerica-cms/blob/master/home/management/commands/pregenerate_redirects.py) for pregenerating redirects for an entire program. It makes redirects from the urls for the listed page and its children to themselves.

## Procedure

### Step 0: For changing a subprogram to a program, make the new program page.

Keep it private for now, but have it match everything from the old page.

### Step 1: Create a redirect in the code, but don't deploy the change yet

See: [redirect views](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/redirects.py) and [modifying urls](https://github.com/newamericafoundation/newamerica-cms/blob/main/newamericadotorg/urls.py#L48-L49)

### Step 2: Run the following command in the Heroku console, with the slug you want to change

The slug will be the old url, replacing `www.newamerica.org` with `/new-america`. So if the old url was `https://www.newamerica.org/old-name/` then you want to use `/new-america/old-name`, and if it was `https://www.newamerica.org/program/old-name/` then you want to use `/new-america/program/old-name`

```
django-admin pregenerate_redirects /new-america/OLD-SLUG
```

### Step 3: Change the slug in the admin (or publish the new page, if changing from subprogram to program)

For changing subprogram to program, additionally move all the pages from under the old page to under the new page. Additionally check for events/publications that are tagged to the subprogram but not under it, in order to change what they're tagged to.

### Step 4: Deploy the code change from Step 1

# Additional note

Events and possibly publications can have an association with a program or subprogram they're not under. This may not carry over when something is switched between being a subprogram and a program