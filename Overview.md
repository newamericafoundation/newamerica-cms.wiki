**New America's 2016 website** is a major upgrade to New America's digital platform, planned for release around April-May 2016. 

## Objectives

Throughout our planning and build process, we have aimed at developing a website that achieves three objectives:

1. **We need to highlight our most timely, important policy work and events.** In building our new site, we recognized that the volume and nature of our most important work constantly changes. Sometimes we want to direct online audiences to one event, like our Annual Conference. At other times we have multiple important stories to share. To address this, we built flexibility into both the homepage of the website, and program landing pages, allowing New America staff to select the number of stories to promote. We also recognized that our most important content can come in different forms: we have time-sensitive stories about events, policy papers, and book launches, and an assortment of long-term initiatives and projects, like Reinventing The Think Tank, The Next Social Contract, and our Homegrown Terrorism Database. We built a homepage template that allows both of these content types to be promoted, while keeping them distinct.

2. **We need to cater to the initiatives and projects that make up programs**. Our new site will allow initiatives and projects to be set up as "sub-programs," with their own secondary navigation and pages, allowing funders, stakeholders, and the wider public to explore our policy work in depth. And our new content management system will allow New America staff to create their own content sections, with their own navigational hierarchy. That means programs will be able to create entire subsites detailing the issues they research, their policy ideas, their data visualizations, or just about anything they need.

3. **We need to provide New America staff with a functional, intuitive content management system.** As users highlighted in our Shared Services Survey, our current website editor is "buggy, inflexible, and difficult to work with." It also uses a poorly implemented static site generator, which adds a needless, lengthily delay when publishing new content. Our new website editor needs to do the basics well: it needs to be intuitive and well tested, and it needs to update website content in real time. 

## Templates

1. **Landing Page Template** (4 hours)
  * Homepage ✓ 95% all components working, final CSS tweaks
  * Program Homepage ✓ 95% all components working, final CSS tweaks
2. **Post Page Template** - all need final CSS tweaks, changing template inheritance slightly (2 hour)
  * Blog Sub-Template - needs larger header (2 hour)
  * Book Sub-Template  ✓ done
  * Event Sub-Template  ✓ done
  * Podcast Sub-Template  ✓ done
  * Policy Paper Sub-Template  ✓ done
  * Press Release Sub-Template  ✓ done
  * In The News Sub-Template  ✓ done
3. **Content Grid Template** (JS- 2 days)
  * Search Results - 50%, needs implementation #Ross
  * Content Grid ✓ _75% Complete - all components working, final CSS tweaks_
4. **Our People Content Grid Template** - (half a day) #Ross
5. **Person Page Template** ✓ _Design Complete, Starting Coding_ (1 day) #Ross
6. **Blog Landing Page Template** ✓ _Design Incomplete_ (half a day)
7. **Subscribe Template** ✓ _Design Complete, Starting Coding_ Simple page template (1 day)
8. **New America Weekly** (5 days) #Ross
9. ** Simple Page Sub-Template (1 day) #Ross
  * Jobs / Jazz API (2 days)
  * Donate page assuming iframe (2 hours)

* CSS editing (2 days)
* Cross browser / testing / feedback implementation (10 days)
* Extra days (3 days)

Templates 1-6 have both **sidebar** and **no-sidebar** versions. Templates 7-9 do not ever appear with sidebars.

Global components: (2 day)

Overall: 3 weeks for core components (April 6), 1 week for NA Weekly (April 13), 2-3 weeks for testing/feedback (May 1)
6-7 weeks from publication

1. **Primary Navigation** ✓✓✓✓ _90% Complete_ - needs updated links, search icon 
2. **Secondary Navigation** ✓✓✓✓ _90% Complete_
3. **Mobile Navigation** ✓✓✓ _80% Complete_ 
4. **Footer** ✓✓✓✓ _90% Complete_

## Information Architecture

### Central Content
* **Homepage** - Landing Page Template
* **Programs**
* **Events**
* **Our Work**
* **Experts**
* **About**
  * **Our Story Landing Page** - Simple Page Template
  * **Press** - Simple Page Template
  * **Jobs** - Simple Page Template
  * **Issues Landing Page** - Simple Page Template
    * **Issue** - Simple Page Template
  * **Our People Landing Page** - Alphabetical Content Grid Template
    * **Person** - Bio Page Template
* **Support**
  * **Support Landing Page** - Simple Page Template
    * **Donate** - Simple Page Template
      * **Donate Confirmation** - Simple Page Template
    * **Funders** - Simple Page Template
    * **Councils** - Simple Page Template
* **Subscribe**
  * **Subscribe Landing Page** - Subscribe Template
    * **Subscription Confirmation Page** - Simple Page Template
* **New America Weekly**
  * **New America Weekly Landing Page** - New America Weekly Landing Page Template
    * **New America Weekly Post Template** - New America Weekly Post Template
* **Search**
  * **Search Results** - Content Grid Template

### Program Content, with Secondary Navigation

* **Program**
  * **Program Landing Page** - Landing Page Template 
* **Our Work**
  * **Program Events Landing Page** - Content Grid Template
    * **Event** - Post Template (with customizations)
  * **Program Blog Posts Landing Page** - Blog Landing Page Template
    * **Blog Post** - Post Template (with customizations)
  * **Program Press Releases Landing Page** - Content Grid Template
    * **Press Release** - Post Template (with customizations)
  * **Program Articles Landing Page** - Content Grid Template
    * **Article** - Post Template (with customizations)
  * **Program Books Landing Page** - Content Grid Template
    * **Book** - Post Template (with customizations)
  * **Program Quoted Landing Page** - Content Grid Template
    * **Quoted** - Post Template (with customizations)
  * **Program Podcasts Landing Page** - Content Grid Template
    * **Podcast** - Post Template (with customizations)
* **About Us**
 * **Program About Us Landing Page** - Simple Page Template
 * **Program Issues Landing Page** - Simple Page Template
    * **Issue** - Simple Page Template
 * **Program Our People Landing Page** - Alphabetical Content Grid Template
    * **Person** - Bio Page Template
 * **Program Funders Page** - Simple Page Template
 * **Program Advisory Council** - Simple Page Template