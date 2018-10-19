# Overview

[Django models map to tables](https://docs.djangoproject.com/en/2.1/topics/db/models/) in a postgres database. All models in na-cms inherit from [Wagtails Page model](http://docs.wagtail.io/en/v2.0/reference/pages/model_reference.html).

While the models provide the schema for the database, url paths and the website's information architecture are defined with Wagtail by setting [`parent_page_types`](http://docs.wagtail.io/en/v2.0/reference/pages/model_reference.html#wagtail.core.models.Page.parent_page_types) and [`subpage_tapes`](http://docs.wagtail.io/en/v2.0/reference/pages/model_reference.html#wagtail.core.models.Page.subpage_types) on a model. So, for instance, in `home.models.HomePage` the following code:

```python
  class HomePage(Page):
    parent_page_types = []
    subpage_types = [
    'programs.Program',
    ...
    ]
```

lets Wagtail know that a `HomePage` can have a `Program` as a subpage and can be a child of nothing (since no `parent_page_types` were defined). This is reflected both in the admin interface navigation and the url routing (e.g wagtail creates a route for `newamerica.org/<program-slug>/`).

## Structure

There are handful of models (**Base Models** below) that provide the backbone for all of New America's data. The basic Wagtail structure is `HomePage > Program [ > Subprogram ] > ContentPage > Post` where a `ContentPage` aggregates all Posts of a given type.

Alternatively, a `SimplePage` allows people to create an arbitrary page directly underneath the `HomePage` or `Program`/`Subprogram` (e.g. `Homepage > SimplePage` or `Program|Subprogram > SimplePage`). They are used exclusively for about pages.

---

# Base Models

## AbstractProgram
`programs.models.AbstractProgram`

Base for Program, Subprogram, and Project pages [see models that inherit from `AbstractProgram`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#program-models)

| field | data type | description |
|:-----:|:---------:|:-----------:|
| name | string | *(deprecated)* alternative name for program. the `title` field from Wagtail's `Page` model is usually sufficient |
| fellowship | boolean | is this a fellowship program? |
| location | boolean | is this a national network location? |
| description | text | short description of program |
| story_excerpt | text | meta tag description and what appears in card |
| story_image | ForeignKey | link to a [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |
| hide_subscription_card | boolean | hide subscription card on program homepage |
| subscription_card_text | text | custom text from subscription card |
| featured_pages | ManyToManyField | any page to be featured on the program homepage |

## Post
`home.models.Post`

The `Post` model is the base for all New America "content types" (blog, report etc.). [See models that inherit from `Post`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#post-models)

| field | data type | description |
|:-----:|:---------:|:-----------:|
| subheading | text | |
| date | date | date of publication / last updated |
| body | streamfield | array of Wagtail [blocks](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/blocks.py#L383) that render post content |
| story_image | ForeignKey | cover image. link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |
| parent_programs | ManyToManyField | |
| post_subprogram | ManyToManyField | |
| post_author | ManyToManyField | link to [`Person`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#person) model |
| post_topic | ManyToManyField | link to [`IssueOrTopic`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#issueortopic) model |
| data_project_external_script | text | *(deprecated)* for legacy dataviz projects, s3 slug to data viz project |
| location | ManyToManyField | link to [`Location`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#location) |

Also see [blocks for Wagtail streamfields](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/blocks.py)

## AbstractContentPage
`programs.models.AbstractContentPage`

Aggregates content of a given type for a `Program`. Only uses fields inherited from `wagtail.core.models.Page`. This is a useful utility for when you want query all content pages like `Page.objects.type(AbstractContentPage)`. [See models that inherit from AbstractContentPage](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#content-page-models)

Every model that inherits from `AbstracContentPage` defines a `content_type` property that returns the model that this page aggregates:

```python
class ProgramBlogPostsPage(Page):
  ...

  @property
  def content_model(self):
      return BlogPost
```

This allows you to query something like

```python
content_page = Page.objects.type(AbstractHomeContentPage).first().specific()
one_post = content_page.content_model.objects.first()
```

## AbstractHomeContentPage
`home.models.AbstractHomeContentPage`

Aggregates content of a given type for the entire site. Only uses fields inherited from `wagtail.core.models.Page`.
[See models that inherit from `AbstractHomeContentPage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#home-content-page-models).

Defines `content_model` property in same manner as `AbstractContentPage`.

## AbstractSimplePage
`home.models.AbstractSimplePage`

Arbitrary page that functions like a post but does not have a content type and does not show up in any feed. Used for About Pages. [See models that inherit from `AbstractSimplePage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#simple-page-models).

| field | data type | description |
|:-----:|:---------:|:-----------:|
| body | streamfield | array of Wagtail [blocks](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/blocks.py#L383) that render post content |
| story_excerpt | text | appears in metatag and card description |
| custom_interface | boolean | if true, page is rendered using react, otherwise uses Django template for a `Post`. [see the Bodies](https://github.com/newamericafoundation/newamerica-cms/wiki/The-Bodies#frontend) |
| story_image | ForeignKey | link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |
| data_project_external_script | text | *(deprecated)* for legacy dataviz projects, s3 slug to data viz project |

---

# Post Models

## Article
`article.models.Article`

A post that promotes work an author published on an external site. Usually simply provides a short excerpt in the `body` field.

| field | data type | description |
|:-----:|:---------:|:-----------:|
| source | text | name of external publication (e.g. Vox) |
| source_url | text | url to article |

## BlogPost
`blog.models.BlogPost`

## Book
`book.models.Book`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| publication_cover_image | ForeignKey | photo of the cover of the book |

## Event
`event.models.Event`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| end_date | date | |
| start_time | datetime | |
| end_time | datetime | |
| host_organization | text | |
| street_address | text | |
| zipcode | text | |
| related_conference | ForeignKey | link to [`Conference`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#conference) page. Conferences do not show up in any feed, so event posts are used to promote conferences |
| rsvp_link | url | url of event signup page |
| soundcloud_url | url | |

## InDepthProject
`in_depth.models.InDepthProject`

*(deprecated)* In Depth Projects were  chapter-based posts that were immersive and interactive. They have been replaced by `Report`. They are comprised of `InDepthSection`s

| field | data type | description |
|:-----:|:---------:|:-----------:|
| about_the_project| RichText | |
| buttons | streamfield | (`button_text`, `button_url`) show up on project cover image. quick links to highlighted section |
| project_logo | ForeignKey | link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#conference) |
| project_logo_link | url | |

## OtherPost
`other_content.models.OtherPost`

Used when programs have a content type that does not fit neatly into article, podcasts, policy papers, etc. Can additionally be organized underneath `OtherPostCategory`.

| field | data type | description |
|:-----:|:---------:|:-----------:|
| other_content_type | ForeignKey | link to [`ProgramOtherPostsPage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#programotherpostspage) to access custom content type name: `other_post_instance.other_content_type.title` |
| category | ForeignKey | link to [`OtherPostCategory`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#otherpostcategory): `other_post_instance.category.title` |

## Podcast
`podcast.models.Podcast`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| soundcloud | streamfield | array of Wagtail embedblock |
| itunes_url | url | |

## PolicyPaper
`policy_paper.models.PolicyPaper`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| publication_cover_image | ForeignKey | link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |
| paper_url | streamfield | *(deprecated)* array of urls |
| attachment | streamfield | |

## PressRelease
`press_release.models.PressRelease`

## Quoted
`quoted.Quoted`

AKA In the News. Promotes when an author is quote in an external publication, does an interview, or has a TV spot.

## Report
`report.models.Report`

A chapter based post with a landing page and sections.

| field | data type | description |
|:-----:|:---------:|:-----------:|
| sections | streamfield | array of sections, each with a `title` and `body`  |
| abstract | RichText | |
| acknowledgements | RichText | |
| featured_sections | streamfield | for landing page, featured section in report with `label`, `description`, `type`, and `url` |
| endnotes | streamfield | list of endnotes (`number`, `note`) |
| attachment | streamfield | |
| dataviz_src | url | url to dataviz script |
| source_word_doc | ForeignKey | source document for [Word Importing](https://github.com/newamericafoundation/newamerica-cms/wiki/Word-Doc-Import) |
| report_pdf | ForeignKey | [generated PDF](https://github.com/newamericafoundation/newamerica-cms/wiki/PDF-Generation) |
| overwrite_sections_on_save | boolean | |
| generate_pdf_on_publish | boolean | |
| partner_logo | ForeignKey | partner logo for use in generated PDF |

Also see [blocks for Wagtail streamfields](https://github.com/newamericafoundation/newamerica-cms/blob/staging/report/blocks.py)


## WeeklyArticle
`weekly.models.WeeklyArticle`

---

# Program Models

## Program
`programs.models.Program`

Homepage for a program. In addition to `AbstracContentPage` and `AbstractSimplePage`, programs can add a [`TopicHomePage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#topichomepage) that aggregates all the program's topics.

| field | data type | description |
|:-----:|:---------:|:-----------:|
| subscription_segments | ManyToManyField | link to [`SubscriptionSegment`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#subscriptionsegment) that are [synced from campaignmonitor](https://github.com/newamericafoundation/newamerica-cms/blob/staging/subscribe/campaign_monitor.py) ⚠️ Be sure to update `subscribe.campaignmonitor` before switching from campaign monitor as a service ⚠️ |

## Subprogram
`programs.models.Subprogram`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| template | ChoiceBlock | (`programs/program.html` or `simple_program.html`) set which template to use for a subprogram |
| programs | ManyToManyField | parent programs |


## Project
`programs.models.Project`

Inherits from Subprogram. Projects are collections of work that are not necessarily organized or funded like a New America Subprogram.

| field | data type | description |
|:-----:|:---------:|:-----------:|
| redirect_page | ForeignKey | `/<program-slug>/<project-slug>/` can be used to [redirect to a particular page or post](https://github.com/newamericafoundation/newamerica-cms/blob/staging/programs/views.py#L15). Used when a program wants a particular Report or In Depth project to show up in `/<program-slug>/projects/` |


---

# Other Models

## HomePage
`home.models.HomePage`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| down_for_maintenance | boolean | if true, all pages return a ['Under Construction' template](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/templates/index.html#L76-L80) |
| subscription_segments | ManyToManyField | link to [`SubscriptionSegment`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#subscriptionsegment) for use in `/subscribe` |
| lead_1, lead_2, lead_3, lead_4 | ForeignKey | lead stories |
| feature_1, feature_2, feature_3 | ForeignKey | featured stories that show up in Highlights card |
| about_pages | streamfield | about pages to show up in top nav about menu |

## Person
`person.models.Person`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| first_name | text | |
| last_name | text | |
| position_at_new_america | text | |
| role | ChoiceBlock | `Board Chair`, `Board Member`, `Fellow`, `Central Staff`, `Program Staff`, `External Author/Former Staff` |
| former | boolean | |
| feature_work_1, feature_work_2, feature_work_3 | ForeignKey | |
| email | text | |
| short_bio | RichText | |
| long_bio | RichText | |
| expert | boolean | *(deprecated)* |
| leadership | boolean | person is on leadership team |
| sort_priority | ChoiceBlock | 1-4, priority to sort in all people lists |
| profile_image | ForeignKey | link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |
| belongs_to_these_programs | ManyToManyField | program association. `PersonProgramRelationhip` also provides program-specific data `group` (`Current Fellows`, `Former Fellows`, `Advisors`, or `Contributing Staff`), `fellowship_position`, and `fellowship_year`|
| belongs_to_these_subprograms | ManyToManyField | subprogram association. `PersonSubprogramRelationship` provides same additional adata as `PersonProgramRelationhip` |
| expertise | ManyToManyField | link to [`IssueOrTopic`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#issueortopic) |
| social_media | streamfield | twitter, facebook, linkedin links |

## OurPeoplePage
`person.models.OurPeoplePage`

Aggregates all people

| field | data type | description |
|:-----:|:---------:|:-----------:|
| page_description | RichText | |
| story_image | ForeignKey | link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |

## OtherPostCategory
`other_content.models.OtherPostCategory`

Optional parent to `OtherPost`. Allows users to organize their posts `/legislative-filings/fcc/filing-123/`

## Location
`home.models.Location`

Allows authors to tag a post to the location the piece is about. So a piece talking about India would tag India. Intended to allow programs to eventually map their content.

In Wagtail Admin, a [custom widget](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/wagtailadmin/widgets.py) takes user input and queries google location api, filling in geolocation and formatted address

| field | data type | description |
|:-----:|:---------:|:-----------:|
| location | text | user input |
| formatted_address | text | read-only filled from gapi |
| street_number | text | read-only filled from gapi |
| street | text | read-only filled from gapi |
| city | text | read-only filled from gapi |
| state_or_province | text | read-only filled from gapi |
| zipcode | text | read-only filled from gapi |
| county | text | read-only filled from gapi |
| country | text | read-only filled from gapi |
| latitude | text | read-only filled from gapi |
| longitude | text | read-only filled from gapi |

## RedirectPage
`home.models.RedirectPage`

Allows users to add a redirects to external sites to featured posts on home page and program pages

| field | data type | description |
|:-----:|:---------:|:-----------:|
| story_excerpt | text | |
| story_image | text | |
| redirect_url | text | url of external site |

## CustomImage
`home.models.CustomImage`

[Read wagtail docs](http://docs.wagtail.io/en/v2.2.2/advanced_topics/images/custom_image_model.html)

## Conference
`conference.models.Conference`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| description | RichText | |
| subheading | text | |
| story_excerpt | text | |
| story_image | ForeignKey | link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |
| about_image | ForeignKey | |
| alternate_logo | ForeignKey | logo to use instead of New America logo at top of Conference template |
| host_organization | text | |
| live_stream | text | live stream url |
| rsvp_link | text | |
| invitation_only | boolean | removes rsvp link from template |
| publish_speakers | boolean | show speakers section in template |
| publish_sessions | boolean | show sessions section in template |
| date | date | |
| street | text | |
| city | text | |
| state | text | |
| zipcode | text | |
| venue_details | text | |
| partner_heading | text | customize sponsors & partners heading block |
| hotel_location_name | text | |
| hotel_street | text | |
| hotel_city | text | |
| hotel_state | text | |
| hotel_zipcode | text | |
| hotel_details | RichText | |
| venue | streamfield | |
| directions | streamfield | |
| speakers | streamfield | |
| partners | streamfield | funders and partners wagtail block |
| sessions | streamfield | conference sessions |

## InDepthSection
`in_depth.models.InDepthSection`

*(deprecated)*

| field | data type | description |
|:-----:|:---------:|:-----------:|
| subheading | RichText | |
| generate_title_panel | boolean | |
| story_excerpt | text | |
| story_image | ForeignKey | link to [`CustomImage`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#customimage) |

## InDepthProfile
`in_depth.models.InDepthProfile`

*(deprecated)*

Takes Driveshaft data from `data_project_external_script` and renders a single row as a table.

Uses a url parameter `/?<value>` to query the column defined by `lookup_field` on the sheet defined by `datasheet_name`...

| field | data type | description |
|:-----:|:---------:|:-----------:|
| datasheet_name | text | name of sheet from Driveshaft data |
| lookup_field | text | column to query on datasheet |
| image_field | text | unknown use |
| body | streamfield | additional content for page |
| subheading | text | |

## BoardAndLeadershipPeoplePage
`person.models.BoardAndLeadershipPeoplePage`

*(deprecated)*

---

# Content Page Models

Pages that aggregate posts of a given content type for a program.

## ProgramArticlesPage
`article.models.ProgramArticlesPage`

## ProgramBlogPostsPage
`blog.models.ProgramBlogPostsPage`

## ProgramBooksPage
`book.models.ProgramBooksPage`

## ProgramOtherPostsPage
`other_content.models.ProgramOtherPostsPage`

## ProgramPodcastsPage
`podcast.models.ProgramPodcastsPage`

## ProgramPolicyPapersPage
`policy_paper.models.ProgramPolicyPapersPage`

## ProgramPressReleasesPage
`press_release.models.ProgramPressReleasesPage`

## ProgramQuotedPage
`quoted.models.ProgramQuotedPage`

## ReportsHomepage
`report.models.ReportHomepage`

## ProgramEventsPage
`event.models.ProgramEventsPage`

## ProgramPeoplePage
`person.models.ProgramPeoplePage`

## TopicHomePage
`issue.models.TopicHomePage`

---

# Home Content Page Models

Pages that aggregate posts of a given content type for the entire site.

## AllArticlesHomePage
`article.models.AllArticlesHomePage`

## AllBlogPostsHomePage
`blog.models.AllBlogPostsHomePage`

## AllBooksHomePage
`book.models.AllBooksHomePage`

## AllOtherPostsHomePage
`other_content.models.AllOtherPostsHomePage`

## AllPodcastsHomePage
`podcast.models.AllPodcastsHomePage`

## AllPolicyPapersHomePage
`policy_paper.models.AllPolicyPapersHomePage`

## AllPressReleasesHomePage
`press_release.models.AllPressReleasesHomePage`

## AllQuotedHomePage
`quoted.models.AllQuotedHomePage`

## AllReportsHomePage
`report.models.AllReportsHomePage`

## AllEventsHomePage
`event.models.AllEventsHomePage`

## AllInDepthHomePage
`in_depth.models.AllInDepthHomePage`

---

# Simple Page Models

## OrgSimplePage
`home.models.OrgSimplePage`

## ProgramSimplePage
`home.models.ProgramSimplePage`

## ProgramAboutHomePage
`home.models.ProgramAboutHomePage`

Each program gets on `ProgramAboutHomePage` that serves from `/<program-slug>/about/`. Any child `ProgramAboutPage` will show up in the about page's side menu

## ProgramAboutPage
`home.models.ProgramAboutPage`

Child pages to `ProgramAboutHomePage`

## IssueOrTopic
`issue.models.IssueOrTopic`

Research area or subject that program focuses on. An `IssueOrTopic` can be infinitely nested with any number of child `IssueOrTopic`s

## JobsPage
`home.models.JobsPage`

Home page for all job or fellowships `/jobs`

## SubscribePage
`home.models.SubscribePage`

Home page from subscribe `subscribe`

## SubscriptionSegment
`subscribe.models.SubscriptionSegment`

Subscription segments are never altered or created by a user. Data is synced from the [campaign monitor api](https://www.campaignmonitor.com/api/) with [`subscribe.campaign_monitor.update_segments`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/subscribe/campaign_monitor.py#L14). The title is given by the subscription segment's

| field | data type | description |
|:-----:|:---------:|:-----------:|
| SegmentID | text | title of subscription list in campaign monitor (e.g. The Week Ahead) |
| ListID | text | campaign monitor list id (is for newamerica list in campaign monitor) |
