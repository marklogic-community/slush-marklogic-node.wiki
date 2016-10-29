# Customization Recipes

Recipes on this page:

- [Add a facet](#add-a-search-facet)
- [Customize Search Results](#customize-search-results)

## Add a [search facet](http://docs.marklogic.com/guide/search-dev/search-api#id_77403)

To add a facet to the default search page, you will need to create a range
index and a search constraint. Once you do that, the out-of-the-box application
will display a facet for that constraint on the search page. (This is done
using the ml-facets directive that is part of the
[ml-search-ng](https://github.com/joemfb/ml-search-ng) library.)

### Step One to add a facet: Create a [range index](http://docs.marklogic.com/guide/admin/range_index)

Range indexes are added to deploy/ml-config.xml. There are comments there with
examples of several kinds of range indexes. You should be able to uncomment one

For example, to add a range element index on `<name>`, add this inside `<database>` and `<range-element-indexes>` elements:

```xml
<range-element-index>
  <scalar-type>string</scalar-type>
  <namespace-uri/>
  <localname>name</localname>
  <collation>http://marklogic.com/collation/codepoint</collation>
  <range-value-positions>false</range-value-positions>
</range-element-index>
```

Then run this to add the index to the server:

    ./ml local bootstrap

### Step Two to add a facet: Create a search constraint

When searching in MarkLogic, [query
options](https://docs.marklogic.com/guide/search-dev/query-options) can be
saved on the server and invoked during the search.
[Constraints](https://docs.marklogic.com/guide/search-dev/query-options#id_95820)
are one type of option.

The out-of-the-box options file is found in `rest-api/config/options/all.xml`.
(Note that, as you expand your app, you can add other search options
configurations and use them in certain searches.)

To add the search constraint we need, add this inside the `<search:options>`
element:

```xml
<constraint name="Name">
  <range type="xs:string" facet="true" collation="http://marklogic.com/collation/codepoint">
    <facet-option>limit=5</facet-option>
    <facet-option>frequency-order</facet-option>
    <facet-option>descending</facet-option>
    <element ns="" name="name"/>
  </range>
</constraint>
```

Then run this to deploy those updated options to the MarkLogic server:

    ./ml local deploy rest

If the index and option are configured correctly, and are populated with some
data, you should see the 'Name' facet on the search page.

## Customize Search Results

For this example, create a few documents using the Create page in the app. After creating a few documents, the search page should look something like this:

![](https://cloud.githubusercontent.com/assets/5972566/19828588/84dc39d8-9dca-11e6-82e8-a8eadf4182f5.png)

Instead of showing the uri for the file, let's use the name of the person in each document. Also, let's always show the company that the person works for in the search results.

There are two changes we have to make in order for this to work:

  1. change the search options to always return the name and company data for each search result
  2. change the search results HTML to display the name and company data

To add the name and company data to the search results coming back from the search query from the MarkLogic search call to the REST API, add an `extract-document-data` config element to `rest-api/config/options/all.xml`:
```
...
<extract-document-data selected="include">
    <extract-path>/name</extract-path>
    <extract-path>/company</extract-path>
  </extract-document-data>

</options>
```

Since this is a change to the search options xml we have to deploy it to the server. Do that by executing `./ml local deploy modules`.

Next, we change the HTML `ui/app/search/search-results.html`. The data we specified in `extract-document-data` will be in `result.extracted.content`. Note that each `extract-path` in `extract-document-data` will appear as a separate array item in `result.extracted.content`. So the name value will be `result.extracted.content[0].name` (note that 0 index) and the company value will be `result.extracted.content[1].company` (note that 1 index).

Change to `ui/app/search/search-results.html` be:
```
<div ng-repeat="result in results">
  <h4>
    <a ui-sref="root.view({uri: result.uri})">{{ result.extracted.content[0].name }}</a>
  </h4>
  <div>Company: {{ result.extracted.content[1].company }}</div>
  <div class="matches">
    <div class="match" ng-repeat="match in result.matches">
      <em ng-repeat="text in match['match-text'] track by $index">
        <span ng-class="{ highlight: !!text.highlight }">{{ text.highlight || text }}</span>
      </em>
    </div>
  </div>
  <hr/>
</div>
```
If you are already running your server using `gulp serve-local` the change should be detected and your browser should automatically refresh. If not, not `gulp build` and then refresh the browser.

Your screen should now look something like this:

![](https://cloud.githubusercontent.com/assets/5972566/19828597/af13a506-9dca-11e6-85e5-120a1d8de5e3.png)