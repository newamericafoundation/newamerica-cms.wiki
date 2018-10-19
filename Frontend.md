# A Hybrid Frontend

In general, any static frontend pages or components are rendered using standard Django/Wagtail templating. For more dynamic pages (Publications list, Report), na-cms uses react in combination with a Django Rest Framework based api endpoint. [See API specs](https://github.com/newamericafoundation/newamerica-cms/wiki/API-spec).

### Whats rendered with Django/Wagtail

* Homepage
* Most post pages (events, articles, blogposts, books, podcast, policy papers, press releases, quote/in the news, about pages)
* Person page
* In Depths
* Conference
* Site trappings (header/menus, footer)

[Read Django templating docs](https://github.com/newamericafoundation/newamerica-cms/wiki/Django-and-Wagtail-Frontend)

### Whats rendered with React

* Program/Subprogram/Project pages
* Weekly Editions/Articles
* Reports
* New America about pages (/our-story, /our-people, /our-funding, /jobs, /share-our-space, /programs)
* Publication lists (/publications, /blogs, /articles etc.)
* Mobile menu

[Read the React docs](https://github.com/newamericafoundation/newamerica-cms/wiki/React-Frontend).

# Overview

All javascript can be found in [`/newamericadotorg/assets/`](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets) with `newamericadotorg.js` as the entry file.

sitewide [reducers](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/reducers.js) | [actions](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/actions.js) | [store](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/store.js)

## newamericadotorg

object exposed globally on the site.

### newamericadotorg.renderDataViz()

All [newamerica-graphics](https://github.com/newamerica-graphics/data-viz-boilerplate) define a global function `window.renderDataViz` that is passed an `HTMLElement`.

`newamericadotorg.renderDataViz` looks for any element with class `na-dataviz` and passes that element to `window.renderDataViz`.

### newamericadotorg.cache

a [store.js](https://github.com/marcuswestin/store.js/#user-content-api) object. Used for caching responses from [`Fetch`](https://github.com/newamericafoundation/newamerica-cms/wiki/React-Frontend#fetch)

### newamericadotorg.react

#### store

a [redux store](https://redux.js.org/api/store) containing the state of all site components:

```javascript
{
  site: {
    scroll: {
      position: 0,
      direction: 'FORWARD',
      events: [], // registered events with newamericadotorg.actions.addScrollEvent()
      isScrolling: false
    },
    searchIsOpen: false,
    mobileMenuIsOpen: false,
    baseUrl: location.hostname,
    isLoading: false,
    windowWidth: 800,
    activeDropdown: HTMLElement
  },

  ...// additional component states.
}
```

#### components

list of all react components available on page

```javascript
newamericadotorg.react.components.cookiesNotification.render()
```

### newamericadotorg.actions

#### addScrollEvent(options)

allows you to attach scroll events to elements using [`trigger-scroll-events.js`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/lib/utils/trigger-scroll-events.js)

```javascript
newamericadotorg.actions.addScrollEvent({
  selector: '.query-selector',
  onEnter: (el, direction) => {}, // fires whenever triggerPoint enters element.
  onLeave: (el, direction) => {}, // fires whenever triggerPoint leaves element.
  onTick: (el, direction, percent_progress) => {}, // fires on each scroll when triggerPoint is inside element
  triggerPoint: 'top', // default: 'top', browser point that will trigger event: top, bottom, or middle
  offset: -500, // triggerPoint offset in pixels
});
```

#### reloadScrollEvents()

reselects elements registered with `addScrollEvents`. Used when content is loaded dynamically.

#### addObserver()

monitor Redux store's state for changes

```javascript
newamericadotorg.actions.addObserver({
  stateName: 'site.scroll.direction',
  onChange: (direction) => {
    switch(direction){
      case 'FOWARD':
        console.log('moving forward');
      case 'REVERSE':
        console.log('move backwards');
      default:
        console.log('???')
    }
  }
});

```

# Removing jQuery

With the exception of In Depth Projects, jQuery is not loaded as a dependency. Instead, all event listeners are defined in [`/newamericadotorg/assets/lib/add-event-listeners.js`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/lib/add-event-listeners.js) (which generally only modify to redux store's state) and [`/newamericadotorg/assets/lib/add-observers.js`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/lib/add-observers.js) (which generally alter how the site is rendered based on the store's state by altering css classes or element style)
