newamerica-cms uses React/Redux to manage New America API calls, maintain a common state across all components on a page, and render pages.

- Develop a consistent approach for New America to integrate dynamic components inside of Django/Wagtail
- Simplify and standardize making API calls
- Develop re-usable components

# Prerequisites

- [Building components with React](https://facebook.github.io/react/docs/introducing-jsx.html)
- React's [Flux](https://facebook.github.io/flux/docs/overview.html) pattern as implemented by [Redux](http://redux.js.org/docs/introduction/ThreePrinciples.html)
- New America's [API spec](https://github.com/newamericafoundation/newamerica-cms/wiki/API-spec)

If you haven't already, take some time to get to know how [React uses a state](https://facebook.github.io/react/docs/state-and-lifecycle.html) to manage rendering components and how [Redux manages a state](http://redux.js.org/docs/basics/DataFlow.html).

# Building na-components

[`na-components`](https://github.com/newamericafoundation/newamerica-cms/tree/staging/newamericadotorg/assets/react) can be full-fledged apps (like the Weekly and Reports), or small components (like the cookies notification):

To build an na-component create a new directory in `newamericadotorg/assets/react` with an `index.js` file:

```javascript
import React from 'react'

const NAME = 'newComponentAPIName';
const ID = 'new-component-id'; // <div id="na-react__new-component" data-attribute-from-html-element="New Component!"></div>
// const MULTI = true; // optional : allows rendering of multiple components.

const APP = ({ attributeFromHtmlElement }) => (
  <div>{attributeFromHTMLElement}</div>
)

export default { APP, NAME, ID };
```

In [`components.core.js`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/components.core.js) ([see codesplitting in webpack doc](https://github.com/newamericafoundation/newamerica-cms/wiki/Webpack)):

```javascript
import reactRenderer from './react-renderer';
// ...

import newComponent from 'new-component/index';

reactRenderer.add(newComponent);
```

This effectively installs/registers the component. When the `newamericadotorg.js` loads, it checks for any elements with id `na-react__new-component-id` and calls `ReactDOM.render(newComponent.APP, element)`.

Add an HTML element to a Django template somewhere and **you're done!**
```html
<div id="na-react__new-component" data-attribute-from-html-element="New Component!"></div>
```

> If you need to render a component after initial page load, elsewhere call `newamericadotorg.react.components['na-react__new-component-id'].render()`

> if you defined `const MULTI = true;`, `reactRenderer` will select for the elements class and **not** its id

> If you need to use Redux for your component, export a constant `REDUCERS`.

```javascript
const REDUCERS = {
  state1: (state={}, action) => { ... },
  state2: (state={}, action) => { ... }
}

export default { APP, ID, NAME, REDUCERS };
```

# Utility Components

## Fetch
`newamericadotorg/assets/react/api/`

Query newamerica's API endpoint with ease.

```javascript
import React from 'react';
import { Fetch } from '../components/API';

const NAME = 'postTitles';
const ID = 'post-titles';

const PostGrid = ({ response, setQueryParam, fetchData }) => (
  <div>
    <button onClick={() => { setQueryParam('program_id', 55, true /* fetch data now */) }}>Change to program_id 55</button>
    {response.results.map((post, i) => (
      <h1 key={`post-${i}`} onClick={()}>{post.title}</h1>
    ))}
  </div>
);

const APP = () => (
  <Fetch name={NAME}
    endpoint='post'
    component={PostGrid}
    fetchOnMount={true}
    initialQuery={{
      program_id: 37
    }}
  />
);

export { APP, NAME, ID };
```

| prop | function | data type |
|:----:|:--------:|:---------:|
| name (required) | api name for this component's state in the redux store `newamericadotorg.react.store.getState().postTitles` | string |
| endpoint (required) | [api endpoint](https://github.com/newamericafoundation/newamerica-cms/wiki/API-spec) | string |
| component | receives all props from fetch (including those you defined) + response data and [redux action functions](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/api/components/props.js#L20-L73) | `React.Component`|
| initialQuery | [api endpoint parameters](https://github.com/newamericafoundation/newamerica-cms/wiki/API-spec) | object |
| baseUrl | default: `location.hostname`. set any baseUrl (e.g. for an external site) | string |
| fetchOnMount | default: false, should component fetch when component mounts? If set to false, you must explicitly call `fetchData` | boolean |
| eager | default: false, should component fetch on any parameter change? setting both `eager` and `fetchOnMount` to true fetches new data whenever the `initialQuery` prop is changed | boolean |

## Filters
`/newamericadotorg/assets/react/components/Filters.js`

Filters are components that modify the URLSearchParams. They are used in conjunction with ReactRouter and `Fetch` to create dynamic pages that change based on the URL. Must be child of `FilterGroup` that receives a [`history`](https://reacttraining.com/react-router/web/api/Router/history-object) and [`location`](https://reacttraining.com/react-router/web/api/Route/location-object) object from ReactRouter and a `response` object from `Fetch`.

```javascript
import React from 'react';
import { Route, Router } from 'react-router-dom';
import { Fetch } from '../components/API';
import { FilterGroup, CategoryFilter } from '../components/Filters';

const Filters = ({ response, history, location }) => (
  <FilterGroup
    response={response}
    history={history}
    location={location}>
    <CategoryFilter
      categories={['social media', 'artificial intelligence', 'machine learning' ]}
    />
  </FilterGroup>
);

class CategoryFetch extends React.Component {

  constructor(props){
    super(props);

    const params = new URLSearchParams(location.search.replace('?', ''));

    this.state = {
      category: params.get('category')
    }
  }

  componentDidUpdate(prevProps){
    if(prevProps.location.search !== this.props.location.search){
      // do something with new search props like fetching new data or:
      const params = new URLSearchParams(location.search.replace('?', ''));
      this.setState({ category: params.get('category') });
    }
  }

  render(){
    const { category } = this.state;
    const { history, location } = this.props; // props from ReactRouter
    return (
      <Fetch name={'post-filter'}
        history={history}
        location={location}
        component={Filters}
        endpoint='post'
        eager={true}
        fetchOnMount={true}
        initialQuery={{
          category
        }} />
    );
  }
}

const APP = () => (
    <Router>
      <Route path='/category/' component={CategoryFetch}/>
    <Router>
);

```

You can define your own filter by extending the base `Filter` class and defining a `handleChange` method. For instance, to define a location filter that takes as a prop an array of locations with a `title` and a `value`:

```javascript
import { Filter } from '../components/Filters';
import { RadioButton } from '../components/Inputs';

class LocationFilter extends Filter {
  handleChange = (event) => {
    const { location, history } = this.props;
    const params = new URLSearchParams(location.search.replace('?', ''));

    if(event.target.value){
      params.set('location', event.target.value);
    } else {
      params.delete('location');
    }

    history.push(`${location.pathname}/?${params.toString()}`);
  }

  render(){
    const { locations, response } = this.props;
    return (
      <form>
        <RadioButton
          label='All'
          value={null}
          checked={!response.params.query.location}
          onChange={this.handleChange} />
        {location.map((loc) => (
          <RadioButton
            key={loc.value}
            label={loc.title}
            value={loc.value}
            checked={response.params.query.location===loc.value}
            onChange={this.handleChange}
          />
        ))}
      </form>
    );
  }
}

```

## InfiniteLoadMore
`newamericadotorg/assets/react/components/InfiniteLoadMore`

Used as a child of `Fetch`, allows you to define a fetch event when scrollPosition is at end of element.

```javascript
import InfiniteLoadMore from '../components/InfiniteLoadMore'

const InfinitePosts = ({ response, fetchAndAppend, setQueryParam }) => (
  <InfiniteLoadMore
    response={response}
    infiniteOnMount={true}
    onNextPage={() => {
      if(!response.hasNext) return false;
      setQueryParam(page, response.page+1);
      return fetchAndAppend;
    }}
    bottomOffset={-document.innerHeight/2}>
    {response.results.map((p) => (
      <h1 key={p.id}>{p.title}</h1>
    ))}
  </InfiniteLoadMore>
);

const APP = () => (
  <Fetch endpoint='post' component={InfinitePosts} />
)
```

| prop | function | data type |
|:----:|:--------:|:---------:|
| response (required) | `Fetch` response object | object |
| onNextPage (required) | function that *must* return a [fetch action function](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/api/components/props.js#L55-L65) that will be called | function |
| infiniteOnMount | default: false, if false, a Load More button will appear that will kick off infinite loading once clicked | bool |
| promptToLoadMore | show Load More button after each fetch | bool |
| bottomOffset | offset for onNextPage to be triggered | number |
