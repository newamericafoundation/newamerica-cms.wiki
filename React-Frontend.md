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
// const MULTI = true; // optional : allows rendering of multiple components <div class="na-react__component-id"></div>

const APP = ({ attributeFromHtmlElement }) => (
  <div>{attributeFromHTMLElement}</div>
)

export default { APP, NAME, ID };
```

In [`components.core.js`](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/components.core.js):

```javascript
import reactRenderer from './react-renderer';
// ...

import newComponent from 'new-component/index';

reactRenderer.add(newComponent);
```

This effectively installs/registers the component. When the `newamericadotorg.js` loads, it checks for any elements with class `na-react__new-component-id` and calls `ReactDOM.render(newComponent.APP, element)`.

Add an HTML element `<div id="na-react__new-component" data-attribute-from-html-element="New Component!"></div>`to a Django template somewhere and you're done!

If you need to render a component after initial page load, elsewhere call `newamericadotorg.react.components['na-react__new-component-id'].render()`

# Components

## Fetch
`newamericadotorg/assets/react/components/Fetch`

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
| component | receives all props from fetch + response object and [redux action functions](https://github.com/newamericafoundation/newamerica-cms/blob/staging/newamericadotorg/assets/react/api/components/props.js#L20-L73) | `React.Component`|
| initialQuery | [api endpoint parameters](https://github.com/newamericafoundation/newamerica-cms/wiki/API-spec) | object |
| baseUrl | default: `location.hostname`. set any baseUrl (e.g. for an external site) | string |
| fetchOnMount | default: false, should component fetch when component mounts? If set to false, you must explicitly call `fetchData` | boolean |
| eager | default: false, should component fetch on any parameter change? |
