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
| story_image | ForeignKey | link to a `CustomImage` |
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
| story_image | ForeignKey | cover image. link to a `CustomImage` |
| parent_programs | ManyToManyField | |
| post_subprogram | ManyToManyField | |
| post_author | ManyToManyField | link to `Person` model |
| post_topic | ManyToManyField | link to `IssueOrTopic` model |
| data_project_external_script | text | *(deprecated)* for legacy dataviz projects, s3 slug to data viz project |
| location | ManyToManyField | link to `Location` |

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
| story_image | ForeignKey | link to `CustomImage` |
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
| related_conference | ForeignKey | link to `Conference` page. Conferences do not show up in any feed, so event posts are used to promote conferences |
| end_date | date | |
| start_time | datetime | |
| end_time | datetime | |
| host_organization | text | |
| street_address | text | |
| zipcode | text | |
| rsvp_link | url | link to event signup page |
| soundcloud_url | url | |

## InDepthProject
`in_depth.models.InDepthProject`

*(deprecated)* In Depth Projects were  chapter-based posts that were immersive and interactive. They have been replaced by `Report`. They are comprised of `InDepthSection`s

| field | data type | description |
|:-----:|:---------:|:-----------:|
| about_the_project| RichText | |
| buttons | streamfield | (`button_text`, `button_url`) show up on project cover image. quick links to highlighted section |
| project_logo | ForeignKey | link to `CustomImage` |
| project_logo_link | url | |

## OtherPost
`other_content.models.OtherPost`

Used when programs have a content type that does not fit neatly into article, podcasts, policy papers, etc. Can additionally be organized underneath `OtherPostCategory`.

| field | data type | description |
|:-----:|:---------:|:-----------:|
| other_content_type | ForeignKey | link to `ProgramOtherPostsPage` to access custom content type name: `other_post_instance.other_content_type.title` |
| category | ForeignKey | link to category: `other_post_instance.category.title` |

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
| publication_cover_image | ForeignKey | link to `CustomImage` |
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
| redirect_page | ForeignKey | `/<program-slug>/<project-slug>/` can be used to [redirect to a particular page or post](https://github.com/newamericafoundation/newamerica-cms/blob/staging/programs/views.py#L15). Used when a program wants to list a particular Report or InDepth in `/<program-slug>/project` |


---

# Other Models

## HomePage
`home.models.HomePage`

## Person
`person.models.Person`

## OurPeoplePage
`person.models.OurPeoplePage`

## Conference
`conference.models.Conference`

## InDepthSection
`in_depth.models.InDepthSection`

## InDepthProfile
`in_depth.models.InDepthProfile`

## Location
`home.models.Location`

## CustomImage
`home.models.CustomImage`

## RedirectPage
`home.models.RedirectPage`

---

# Content Page Models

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

## TopicHomePage
`issue.models.IssueOrTopic`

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

## ProgramAboutPage
`home.models.ProgramAboutPage`

## IssueOrTopic
`issue.models.IssueOrTopic`

## JobsPage
`home.models.JobsPage`

## SubscribePage
`home.models.SubscribePage`

## SubscriptionSegment
`subscribe.models.SubscriptionSegment`
