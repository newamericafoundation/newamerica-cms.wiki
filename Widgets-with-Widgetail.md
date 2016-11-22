**[See Widgetail repo](https://github.com/newamericafoundation/widgetail)**

# Table of Contents
- [React/Redux Basics](#reactredux-basics)
- [Example](#example-simple-widget-for-listing-posts)
- [Adding Your Own Reducers](#adding-your-own-reducers)
- [Widgetail Helper Components](#widgetail-components)

# Objective

- **Primary:** Develop a consistent approach for New America to integrate dynamic components inside of Wagtail
- Simplify and standardize making external API calls
- Develop re-usable components

Widgetail uses React/Redux to manage New America API interactions, maintain a common state across all widgets on a page, and render HTML.

## Prerequisites

- Familiarity with [building components with React](https://facebook.github.io/react/docs/introducing-jsx.html)
- Understanding of React's [Flux](https://facebook.github.io/flux/docs/overview.html) pattern as implemented by [Redux](http://redux.js.org/docs/introduction/ThreePrinciples.html)
- Review New America's [API spec](API spec)
- Local copy of [Widgetail](https://github.com/newamericafoundation/widgetail)


# React/Redux Basics

If you haven't already, take some time to get to know how [React uses a state](https://facebook.github.io/react/docs/state-and-lifecycle.html) to manage rendering components and how [Redux manages a state](http://redux.js.org/docs/basics/DataFlow.html).

**The gist:**

With Redux, the state is handled by a `store` object. When you want to update the state, you `dispatch` `actions` to your `reducers` which determine how the state should be modified. After the state is updated, all components that are connected to the `store` are automatically re-evaluated by Redux/React and re-rendered if necessary.

Phew! That's a lot of jargon! The following sections will hopefully provide some context and make it easier to get started building widgets for New America.

# Example: simple widget for listing posts

Widgetail provides a few [helper components](#widgetail-components) for interacting with external APIs, so there generally would be no need to write your own actions or reducers. The basic steps would then be:

1. [Define a component for fetching new data](#define-a-component-for-fetching-data)
2. [Define a component for rendering fetched data](#define-a-component-for-rendering-fetched-data)
3. [Setup widget for integration with Widgetail](#setup-widget-for-integration-with-widgetail)
4. [Integrate widget with Widgetail](#integrate-widget-with-widgetail)

The following example walks through creating a simple widget that lists posts based on content type.

## Define a component for fetching data

inside `/src/widgets` create a new directory with the name `posts_list`.

Then create a file `component.fetch.js`:

```javascript
import { Component, PropTypes } from 'react';
import { connect } from 'react-redux';
import { APIForm } from '../../router/components';

/**
Give the widget a name. This name will also be used to
access data from the state
**/
const WIDGET = 'POSTS_LIST';

class Filter extends Component {
  render(){
    return (
      <APIForm widget={WIDGET} endpoint={'post'} eager={true}>
        <Select contentTypes={this.props.contentTypes}></Select>
      </APIForm>
    );
  }
}

class Select extends Component {
  static propTypes = {
    contentTypes: PropTypes.array.isRequired
  }

  render() {
    return (
      <select
        onChange={()=>{ this.props.setParam('content_type', e.target.value) }}>
        {this.props.contentTypes.map((type, i) =>
          <option key={i} value={type.api_name}>{type.name}</option>)}
      </select>
    );
  }
}
```
Here, we wrap our fetching component in Widgetail's `APIForm`.
This will allow us to set API parameters and make calls
using properties inherited from `APIForm`.

[See details on Widgetail components](#widgetail-components)

Next, lets make these components compatible with Redux:

```javascript
const mapStateToProps = state => ({
  contentTypes: state.results.meta.content_types || []
});

/**
Create a new element that is compatible with Redux
**/
export default connect(
  mapStateToProps
)(Filter);
```
Remember in the `Select` component we defined earlier, we set a required
propType `contentTypes`. The `mapStateToProps` function will set that property from Widgetail's current state.

**Note:** By default, Widgetail fetches all New America metadata on load, so it's available to you in the state's `results` object.

## Define a component for rendering fetched data

create a new file `component.render.js`:

```javascript
import { Component } from 'react';
import { connect } from 'react-redux';

/**
This name needs to be same as the name in your fetch component.
A React convention is to store all your constants in a separate file
and import them.
**/
const WIDGET = 'POSTS_LIST';

class PostsList extends Component {
  render() {
    return (
      <ul>{this.props.posts.map(post =>
          <li key={post.id}>{post.title}</li>)}
      </ul>
    )
  }
}

const mapStateToProps = state => ({
  posts: state.results[WIDGET] || []
});

export default connect(
  mapStateToProps
)(PostsList);
```
Widgetail stores all fetched results in a `results` object. Fetched data is accessible
from there with the name of your widget. Here, `mapStateToProps` binds the results
from `componenent.fetch` to `PostsList`'s props

## Setup widget for integration with Widgetail

Next, let's put it all together so we can integrate our widget with Widgetail.

Create a new file `index.js`:
```javascript
import Fetch from './component.fetch';
import Render from './component.render';

const ID = 'posts-list';
const NAME = 'POSTS_LIST';
const APP = () => (
  <div>
    <Fetch />
    <Render />
  </div>
);

export default { ID, NAME, APP };
```

All of the above exports are required and must be exported as `default`;

- **ID**: The DOM id for this component. It will ultimately be
prefixed with `widgetail__`, so to use this widget, add
`<div id="widgetail__posts-list"></div>` to your document
- **NAME**: This will be the name used to access widget programatically
e.g: `widgetail.POSTS_LIST()`
- **APP**: your fully composed React component

## Integrate widget with Widgetail

Open `/src/installed_widgets.js` and add the following line:

```javascript
export {default as POSTS_LIST} from './widgets/posts_list/index';
```

**DONE!** Now in your document, add an element with the id `widgetail__posts-list`
to test out your widget!

# Adding Your Own Reducers

**It's important that the name of your reducer is unique from existing reducers `params` and `results`.**

Before writing your own action creators, make sure you take advantage of some of the existing action creators in `/router/actions` before writing your own.

- **setParam(&lt;Widget Name&gt;, {&lt;key&gt;, &lt;value&gt;})**: set a query parameter for your widget's API call
- **setEndpoint(&lt;Widget Name&gt;, &lt;endpoint&gt;)**: set an endpoint for your widget's API call
- **fetch(&lt;Widget Name&gt;)**: make an API call for your widget based on widget's params. Results go to `state.results[<Widget Name>]`
- **receiveResults(&lt;Widget Name&gt;, &lt;results&gt;)**: define data for your widget without fetching from an external resource. Results go to `state.results[<Widget Name>]`

Once you've defined your reducers, add them as a *single object* to your widget's [default exports](#setup-widget-for-integration-with-widgetail)

```javascript
import * as REDUCERS from './reducers';

/// ... the rest of your settings

export default { ID, NAME, APP, REDUCERS };

```

# Widgetail Components

## `API`

A component that wraps elements in a `<div></div>` element and handles making API calls and updating the state. It also provides its *direct* children with a handful of useful `props`:

- **setParam(&lt;key&gt;, &lt;value&gt;)**: set a query parameter for your API call
- **setEndpoint(&lt;API endpoint&gt;)**: set the New America API endpoint *(options: `post`, `author`, or `meta`)*
- **fetch()**: make an API call
- **setBase(&lt;API base url&gt;)**

APIForm has 2 mandatory properties and 2 optional:
- **widget**: the name of the widget
- **endpoint**: the New America API endpoint *(options: `post`, `author`, or `meta`)*
- **eager** *(optional)*: Boolean property *(default: `false`)*. If set to true, API calls will be made whenever a parameter changes
- **base** *(optional)*: Fetch data from an external API besides New America's CMS *(production default: '`//newamerica.org/api/`', development default: '`//localhost:8000/api/`')*.


## `APIForm`

A component which is identical to `API` except it wraps components in a `<form></form>` element.
