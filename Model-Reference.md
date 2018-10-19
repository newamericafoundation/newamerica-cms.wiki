# Overview

[Django models map to tables](https://docs.djangoproject.com/en/2.1/topics/db/models/) in a postgres database. All models in na-cms inherit from [Wagtails Page model](http://docs.wagtail.io/en/v2.0/reference/pages/model_reference.html). While the models provide the schema for the database, url paths and the website's information architecture are defined with Wagtail by setting [`parent_page_types`](http://docs.wagtail.io/en/v2.0/reference/pages/model_reference.html#wagtail.core.models.Page.parent_page_types) and [`subpage_tapes`](http://docs.wagtail.io/en/v2.0/reference/pages/model_reference.html#wagtail.core.models.Page.subpage_types) on a model. So, for instance, in `home.models.HomePage` the following code:

```python
  class HomePage(Page):
    parent_page_types = []
    subpage_types = [
    'programs.Program',
    ...
    ]
```

lets Wagtail know that a `HomePage` can have a `Program` as a subpage and can be a child of nothing (since no `parent_page_types` were defined). This is reflected both in the admin interface navigation and the url routing (e.g wagtail creates a route for `newamerica.org/<program-slug>/`).

There are handful of models (**Base Models** below) that provide the backbone for all of New America's data. The basic structure is `HomePage > Program [ > Subprogram ] > ContentPage > Post` where a `ContentPage` aggregates all Posts of a given type.

Alternatively, a `SimplePage` allows people to create an arbitrary page directly underneath the HomePage or `Program`/`Subprogram` (`Homepage > SimplePage` or `Program|Subprogram > SimplePage`). They are used exclusively for about pages.

# Base Models

## AbstractProgram
`programs.models.AbstractProgram`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| name | string | *deprecated?* alternative name for program. the `title` field from Wagtail's `Page` model is usually sufficient |
| fellowship | boolean | is this a fellowship program? |
| location | boolean | is this a national network location? |
| description | text | short description of program |
| story_excerpt | text | meta tag description and what appears in card |
| story_image | ForeignKey | *deprecated* |
| hide_subscription_card | boolean | hide subscription card on program homepage |
| subscription_card_text | text | custom text from subscription card |
| featured_pages | ManyToManyField | any page to be featured on the program homepage |

[see models that inherit from `AbstractProgram`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#program-models)

## Post
`home.models.Post`

| field | data type | description |
|:-----:|:---------:|:-----------:|
| subheading | text | |
| date | date | date of publication / last updated |
| body | streamfield | array of Wagtail blocks that render post content |
| story_image | ForeignKey | cover image |
| parent_programs | ManyToManyField | |
| post_subprogram | ManyToManyField | |
| post_author | ManyToManyField | link to `Person` model |
| post_topic | ManyToManyField | link to `IssueOrTopic` model |
| data_project_external_script | text | *deprecated* for legacy dataviz project, s3 slug to data viz project |

[see models that inherit from `Post`](https://github.com/newamericafoundation/newamerica-cms/wiki/Model-Reference#post-models)


## AbstractContentPage
`programs.models.AbstractContentPage`

## AbstractHomeContentPage
`home.models.AbstractHomeContentPage`

## AbstractSimplePage
`home.models.AbstractSimplePage`

---

# Post Models

## Article
`article.models.Article`

## BlogPost
`blog.models.BlogPost`

## Book
`book.models.Book`

## OtherPost
`other_content.models.OtherPost`

## Podcast
`podcast.models.Podcast`

## PolicyPaper
`policy_paper.models.PolicyPaper`

## PressRelease
`press_release.models.PressRelease`

## Quoted
`quoted.Quoted`

## Report
`report.models.Report`

## WeeklyArticle
`weekly.models.WeeklyArticle`

## InDepthProject
`in_depth.models.InDepthProject`

## Event
`event.models.Event`

---

# Program Models

## Program
`programs.models.Program`

## Subprogram
`programs.models.Subprogram`

## Project
`programs.models.Project`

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
