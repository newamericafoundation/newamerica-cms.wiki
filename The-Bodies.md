## Backend

### Program redirects

Occasionally a Subprogram will change a name or be promoted to a Program and will want to change their slug. This has happened a few times, and was solved by creating [redirect views](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/redirects.py) and [modifying urls](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/urls.py#L48-L49)

We additionally [created](https://github.com/newamericafoundation/newamerica-cms/pull/1440) a [command](https://github.com/newamericafoundation/newamerica-cms/blob/master/home/management/commands/pregenerate_redirects.py) for pregenerating redirects for an entire program. It makes redirects from the urls for the listed page and its children to themselves. Before changing things, run the following command, replacing "bretton-woods-ii" with the path for the program to create redirects for:

```
django-admin pregenerate_redirects /new-america/bretton-woods-ii
```


### JSON serialized blocks

We experimented with building block templates that use javascript by [serializing the block data](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/blocks.py#L141-L179) into a json string that is set as an attribute on a div or as a parameter in a javascript function. This made for unreliable/unpredictable JSON strings in HTML and ultimately made the blocks harder to maintain since modifying the block means you have to also modify the custom serializer.

### Fellowship year breaks yearly
You can just run makemigrations in January, or we could fix [#1471](https://github.com/newamericafoundation/newamerica-cms/issues/1471)

## Lots of deprecated code

There are many places where code has not been removed where it is not being used. Particularly on pages that aggregate content.

---

## Frontend

### Sitewide about pages

We wanted to quickly design sitewide about pages (`/our-story`, `/our-people`, `/our-funding`, `/press`, `/jobs`, `/fellowships`, `/share-our-space`). Ideally we would have modeled new data in wagtail for these pages and built them using a standard templating system. However, since we didn't want to make any definitive decisions about the data model, I opted to hack an existing block (the [PanelBlock](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/blocks.py#L397-L405)) that was flexible enough to make different data structures and use an [API serializer](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/api/home/serializers.py#L29-L66) and an equally incomprehensible set of [React components](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets/react/home-panels). Apologies in advance. You can turn off the React rendering by unchecking [`custom_interface`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#abstractsimplepage)

When you want to replace these pages, just tear down all those pieces and model about pages properly.

### Rendering previews for react-based pages
(Reports, Programs, Weekly)

Since `Fetch` pulls most recent data from API endpoint, an `initial_state` with draft data is set for a Report|Program|WeeklyEdition in [get_context](https://github.com/newamericafoundation/newamerica-cms/blob/staging/report/models.py#L150-L154) and [added to the template](https://github.com/newamericafoundation/newamerica-cms/blob/staging/report/templates/report/report.html#L8-L10) as `window.initialState`. The React component checks for an `initialState` and queries the endpoint only if it doesn't exist.


### Timeline

[see here](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets/modules/timeline). Lots of styling issues and reliability issues.

### In Depth Shims

[see here](https://github.com/newamericafoundation/newamerica-cms/blob/staging/in_depth/templates/in_depth/style-shim.html) fixes for incompatible stylings for data viz projects between 2016 site and 2018 site. This template is only imported on In Depth projects.

---

## Other confusing things

### Programs in the navigation dropdown

Changing the name of a program on the page itself will change it in the dropdown, but it won't show up immediately. Run `python manage.py clear_cache` to see it sooner.

The headings in the program dropdown are hard coded [here](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/templates/components/header_program_dropdown.html).
