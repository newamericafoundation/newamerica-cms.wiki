<html>
  <h1>New America API</h1>
    <div class="app-desc">An API for accessing New America's CMS data</div>
    <div class="app-desc">Version: 1.0.0</div>
    <div class="app-desc">BasePath:/api</div>
  <h2>Access</h2>
  <h2><a name="__Methods">Methods</a></h2>
  [ Jump to <a href="#__Models">Models</a> ]

  <h2>Table of Contents </h2>
  <div class="method-summary"></div>
  <ol>
  <li><a href="#postGet"><code><span class="http-method">get</span> /post</code></a></li>
  <li><a href="#authorGet"><code><span class="http-method">get</span> /author</code></a></li>
  <li><a href="#metaGet"><code><span class="http-method">get</span> /meta</code></a></li>
  <li><a href="#metaContentTypesGet"><code><span class="http-method">get</span> /meta/content</code></a></li>
  <li><a href="#metaProgramsGet"><code><span class="http-method">get</span> /meta/program</code></a></li>
  <li><a href="#metaSubprogramsGet"><code><span class="http-method">get</span> /meta/subprogram</code></a></li>
  </ol>

    <div class="method"><a name="postGet"/>
      <div class="method-path">

      <pre class="get"><code class="huge"><span class="http-method">get</span> /post</code></pre></div>
      <div class="method-summary">Posts (<span class="nickname">postGet</span>)</div>
      <div class="method-notes">All posts  </div>





      <h3 class="field-label">Query parameters</h3>
      <div class="field-items">
        <div class="param">**program** (optional)</div>

        <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; limit by parent program </div><div class="param">**content_type** (optional)</div>

        <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; type of content </div><div class="param">**subprogram** (optional)</div>

        <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; associate subprogram </div><div class="param">**after** (optional)</div>

        <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; inclusive greater than start date format: date</div><div class="param">**before** (optional)</div>

        <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; inclusive less than end date format: date</div>
      </div>  <!-- field-items -->


      <h3 class="field-label">Return type</h3>
      <div class="return-type">
        array[<a href="#Post">Post</a>]

      </div>

      <!--Todo: process Response Object and its headers, schema, examples -->

      <h3 class="field-label">Example data</h3>
      <div class="example-data-content-type">Content-Type: application/json</div>
      <pre class="example"><code>[ {
    "date" : "2000-01-23T04:56:07.000+00:00",
    "content_type" : {
      "api_name" : "aeiou",
      "name" : "aeiou"
    },
    "story_excerpt" : "aeiou",
    "id" : "aeiou",
    "programs" : [ {
      "name" : "aeiou",
      "description" : "aeiou",
      "logo" : "aeiou",
      "id" : "aeiou",
      "subprograms" : [ {
        "name" : "aeiou",
        "id" : "aeiou",
        "url" : "aeiou"
      } ],
      "url" : "aeiou"
    } ],
    "subprograms" : [ "" ],
    "title" : "aeiou",
    "subheading" : "aeiou",
    "url" : "aeiou",
    "story_image" : "aeiou"
  } ]</code></pre>

      <h3 class="field-label">Produces</h3>
      This API call produces the following media types according to the <span class="header">Accept</span> request header;
      the media type will be conveyed by the <span class="heaader">Content-Type</span> response header.
      <ul>
        <li><code>application/json</code></li>
      </ul>

      <h3 class="field-label">Responses</h3>
      <h4 class="field-label">200</h4>
      An array of posts

      <h4 class="field-label">0</h4>
      Unexpected error
          <a href="#Error">Error</a>
    </div> <!-- method -->
    <hr/>

  <div class="method"><a name="authorGet"/>
    <div class="method-path">

    <pre class="get"><code class="huge"><span class="http-method">get</span> /author</code></pre></div>
    <div class="method-summary">Author Bio (<span class="nickname">authorGet</span>)</div>
    <div class="method-notes"></div>





    <h3 class="field-label">Query parameters</h3>
    <div class="field-items">
      <div class="param">**program** (optional)</div>

      <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; limit authors by programs </div><div class="param">**subprogram** (optional)</div>

      <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; limit authors by subprograms </div><div class="param">**role** (optional)</div>

      <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; search by role&#39;s name name </div><div class="param">**name** (optional)</div>

      <div class="param-desc"><span class="param-type">Query Parameter</span> &mdash; search by author&#39;s name </div>
    </div>  <!-- field-items -->


    <h3 class="field-label">Return type</h3>
    <div class="return-type">
      array[<a href="#Author">Author</a>]

    </div>

    <!--Todo: process Response Object and its headers, schema, examples -->

    <h3 class="field-label">Example data</h3>
    <div class="example-data-content-type">Content-Type: application/json</div>
    <pre class="example"><code>[ {
  "profile_image" : "aeiou",
  "full_name" : "aeiou",
  "role" : "aeiou",
  "short_bio" : "aeiou",
  "last_name" : "aeiou",
  "long_bio" : "aeiou",
  "id" : "aeiou",
  "position" : "aeiou",
  "first_name" : "aeiou",
  "posts" : [ {
    "date" : "2000-01-23T04:56:07.000+00:00",
    "content_type" : {
      "api_name" : "aeiou",
      "name" : "aeiou"
    },
    "story_excerpt" : "aeiou",
    "id" : "aeiou",
    "programs" : [ {
      "name" : "aeiou",
      "description" : "aeiou",
      "logo" : "aeiou",
      "id" : "aeiou",
      "subprograms" : [ {
        "name" : "aeiou",
        "id" : "aeiou",
        "url" : "aeiou"
      } ],
      "url" : "aeiou"
    } ],
    "subprograms" : [ "" ],
    "title" : "aeiou",
    "subheading" : "aeiou",
    "url" : "aeiou",
    "story_image" : "aeiou"
  } ]
} ]</code></pre>

    <h3 class="field-label">Produces</h3>
    This API call produces the following media types according to the <span class="header">Accept</span> request header;
    the media type will be conveyed by the <span class="heaader">Content-Type</span> response header.
    <ul>
      <li><code>application/json</code></li>
    </ul>

    <h3 class="field-label">Responses</h3>
    <h4 class="field-label">200</h4>
    An array of authors

    <h4 class="field-label">0</h4>
    Unexpected error
        <a href="#Error">Error</a>
  </div> <!-- method -->
  <hr/>
  <div class="method"><a name="metaGet"/>
    <div class="method-path">

    <pre class="get"><code class="huge"><span class="http-method">get</span> /meta</code></pre></div>
    <div class="method-summary">Meta Data (<span class="nickname">metaGet</span>)</div>
    <div class="method-notes">Get data about content types, programs and subprograms</div>







    <h3 class="field-label">Return type</h3>
    <div class="return-type">
      <a href="#Meta">Meta</a>

    </div>

    <!--Todo: process Response Object and its headers, schema, examples -->

    <h3 class="field-label">Example data</h3>
    <div class="example-data-content-type">Content-Type: application/json</div>
    <pre class="example"><code>{
  "content_types" : [ {
    "api_name" : "aeiou",
    "name" : "aeiou"
  } ],
  "programs" : [ {
    "name" : "aeiou",
    "description" : "aeiou",
    "logo" : "aeiou",
    "id" : "aeiou",
    "subprograms" : [ {
      "name" : "aeiou",
      "id" : "aeiou",
      "url" : "aeiou"
    } ],
    "url" : "aeiou"
  } ],
  "subprograms" : [ {
    "name" : "aeiou",
    "parent_programs" : [ "" ],
    "id" : "aeiou"
  } ]
}</code></pre>

    <h3 class="field-label">Produces</h3>
    This API call produces the following media types according to the <span class="header">Accept</span> request header;
    the media type will be conveyed by the <span class="heaader">Content-Type</span> response header.
    <ul>
      <li><code>application/json</code></li>
    </ul>

    <h3 class="field-label">Responses</h3>
    <h4 class="field-label">200</h4>
    Object of content_type, programs and subprograms
        <a href="#Meta">Meta</a>
  </div> <!-- method -->
  <hr/>
  <div class="method"><a name="metaContentTypesGet"/>
    <div class="method-path">

    <pre class="get"><code class="huge"><span class="http-method">get</span> /meta/content_type</code></pre></div>
    <div class="method-summary">Content Types (<span class="nickname">metaContentTypesGet</span>)</div>
    <div class="method-notes">get list of all content types</div>


    <h3 class="field-label">Return type</h3>
    <div class="return-type">
      <a href="#ContentType">ContentType</a>

    </div>

    <!--Todo: process Response Object and its headers, schema, examples -->

    <h3 class="field-label">Example data</h3>
    <div class="example-data-content-type">Content-Type: application/json</div>
    <pre class="example"><code>{
  "api_name" : "aeiou",
  "name" : "aeiou"
}</code></pre>

    <h3 class="field-label">Produces</h3>
    This API call produces the following media types according to the <span class="header">Accept</span> request header;
    the media type will be conveyed by the <span class="heaader">Content-Type</span> response header.
    <ul>
      <li><code>application/json</code></li>
    </ul>

    <h3 class="field-label">Responses</h3>
    <h4 class="field-label">200</h4>
    List of all post content types
        <a href="#ContentType">ContentType</a>
  </div> <!-- method -->
  <hr/>

  <div class="method"><a name="metaProgramsGet"/>
    <div class="method-path">

    <pre class="get"><code class="huge"><span class="http-method">get</span> /meta/program</code></pre></div>
    <div class="method-summary">Programs (<span class="nickname">metaProgramsGet</span>)</div>
    <div class="method-notes">get list of all programs</div>







    <h3 class="field-label">Return type</h3>
    <div class="return-type">
      <a href="#Program">Program</a>

    </div>

    <!--Todo: process Response Object and its headers, schema, examples -->

    <h3 class="field-label">Example data</h3>
    <div class="example-data-content-type">Content-Type: application/json</div>
    <pre class="example"><code>{
  "name" : "aeiou",
  "description" : "aeiou",
  "logo" : "aeiou",
  "id" : "aeiou",
  "subprograms" : [ {
    "name" : "aeiou",
    "id" : "aeiou",
    "url" : "aeiou"
  } ],
  "url" : "aeiou"
}</code></pre>

    <h3 class="field-label">Produces</h3>
    This API call produces the following media types according to the <span class="header">Accept</span> request header;
    the media type will be conveyed by the <span class="heaader">Content-Type</span> response header.
    <ul>
      <li><code>application/json</code></li>
    </ul>

    <h3 class="field-label">Responses</h3>
    <h4 class="field-label">200</h4>
    Program list information
        <a href="#Program">Program</a>
    <h4 class="field-label">0</h4>
    Unexpected error
        <a href="#Error">Error</a>
  </div> <!-- method -->
  <hr/>

    <div class="method"><a name="metaSubprogramGet"/>
      <div class="method-path">

      <pre class="get"><code class="huge"><span class="http-method">get</span> /meta/subprogram</code></pre></div>
      <div class="method-summary">Subprograms (<span class="nickname">metaSubprogramGet</span>)</div>
      <div class="method-notes">get list of all subprograms</div>

      <h3 class="field-label">Return type</h3>
      <div class="return-type">
        <a href="#Subprogram">Subprogram</a>

      </div>

      <!--Todo: process Response Object and its headers, schema, examples -->

      <h3 class="field-label">Example data</h3>
      <div class="example-data-content-type">Content-Type: application/json</div>
      <pre class="example"><code>{
    "name" : "aeiou",
    "id" : "aeiou",
    "url": "aeiou",
    "parent_programs" : [ {
      "name" : "aeiou",
      "id" : "aeiou",
      "url" : "aeiou"
    } ]
  }</code></pre>

      <h3 class="field-label">Produces</h3>
      This API call produces the following media types according to the <span class="header">Accept</span> request header;
      the media type will be conveyed by the <span class="heaader">Content-Type</span> response header.
      <ul>
        <li><code>application/json</code></li>
      </ul>

      <h3 class="field-label">Responses</h3>
      <h4 class="field-label">200</h4>
      Program list information
          <a href="#Program">Program</a>
      <h4 class="field-label">0</h4>
      Unexpected error
          <a href="#Error">Error</a>
    </div> <!-- method -->
    <hr/>

  <h2><a name="__Models">Models</a></h2>
  [ Jump to <a href="#__Methods">Methods</a> ]

  <h2>Table of Contents</h2>
  <ol>
    <li><a href="#Author"><code>Author</code></a></li>
    <li><a href="#ContentType"><code>ContentType</code></a></li>
    <li><a href="#Error"><code>Error</code></a></li>
    <li><a href="#Meta"><code>Meta</code></a></li>
    <li><a href="#Post"><code>Post</code></a></li>
    <li><a href="#Post_content_type"><code>Post_content_type</code></a></li>
    <li><a href="#Program"><code>Program</code></a></li>
    <li><a href="#Program_subprograms"><code>Program_subprograms</code></a></li>
    <li><a href="#Subprogram"><code>Subprogram</code></a></li>
  </ol>

  <div class="model">
    <h3 class="field-label"><a name="Author">Author</a> </h3>
    <div class="field-items">
      <div class="param">id (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> unique id </div>
<div class="param">full_name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> full name of author </div>
<div class="param">first_name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> author&#39;s first name </div>
<div class="param">last_name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> author&#39;s last name </div>
<div class="param">profile_image (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> absolute path to author&#39;s image </div>
<div class="param">role (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> e.g executive, central </div>
<div class="param">short_bio (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">long_bio (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">position (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> position at new america </div>
<div class="param">posts (optional)</div><div class="param-desc"><span class="param-type"><a href="#Post">array[Post]</a></span>  </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="ContentType">ContentType</a> </h3>
    <div class="field-items">
      <div class="param">api_name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> api name used for querying content types </div>
<div class="param">name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> human-friendly name </div>
    </div>  <!-- fieeld-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="Error">Error</a> </h3>
    <div class="field-items">
      <div class="param">code (optional)</div><div class="param-desc"><span class="param-type"><a href="#integer">Integer</a></span>  format: int32</div>
<div class="param">message (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">fields (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="Meta">Meta</a> </h3>
    <div class="field-items">
      <div class="param">programs (optional)</div><div class="param-desc"><span class="param-type"><a href="#Program">array[Program]</a></span>  </div>
<div class="param">subprograms (optional)</div><div class="param-desc"><span class="param-type"><a href="#Subprogram">array[Subprogram]</a></span>  </div>
<div class="param">content_type (optional)</div><div class="param-desc"><span class="param-type"><a href="#ContentType">array[ContentType]</a></span>  </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="Post">Post</a> </h3>
    <div class="field-items">
      <div class="param">id (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> A unique string </div>
<div class="param">title (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> title of post </div>
<div class="param">subheading (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> subheading for </div>
<div class="param">date (optional)</div><div class="param-desc"><span class="param-type"><a href="#date">date</a></span> publication date format: date</div>
<div class="param">content_type (optional)</div><div class="param-desc"><span class="param-type"><a href="#Post_content_type">Post_content_type</a></span>  </div>
<div class="param">programs (optional)</div><div class="param-desc"><span class="param-type"><a href="#Program">array[Program]</a></span> all associated programs </div>
<div class="param">subprograms (optional)</div><div class="param-desc"><span class="param-type"><a href="#Program">array[Program]</a></span> all associate subprograms </div>
<div class="param">url (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> absolute path to post </div>
<div class="param">story_excerpt (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> short excerpt for post </div>
<div class="param">story_image (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> absolute path to post&#39;s cover image </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="Post_content_type">Post_content_type</a> </h3>
    <div class="field-items">
      <div class="param">name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">api_name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="Program">Program</a> </h3>
    <div class="field-items">
      <div class="param">id (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> Unique identifier </div>
<div class="param">description (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> Description of program. </div>
<div class="param">name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> Display name of product. </div>
<div class="param">url (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> absolute path to program&#39;s home page </div>
<div class="param">subprograms (optional)</div><div class="param-desc"><span class="param-type"><a href="#Program_subprograms">array[Program_subprograms]</a></span>  </div>
<div class="param">logo (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span> Image URL for program&#39;s logo </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="Program_subprograms">Program_subprograms</a> </h3>
    <div class="field-items">
      <div class="param">id (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">url (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
    </div>  <!-- field-items -->
  </div>
  <div class="model">
    <h3 class="field-label"><a name="Subprogram">Subprogram</a> </h3>
    <div class="field-items">
      <div class="param">id (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">name (optional)</div><div class="param-desc"><span class="param-type"><a href="#string">String</a></span>  </div>
<div class="param">parent_programs (optional)</div><div class="param-desc"><span class="param-type"><a href="#Program_subprograms">array[Program_subprograms]</a></span>  </div>
    </div>  <!-- field-items -->
  </div>

</html>
