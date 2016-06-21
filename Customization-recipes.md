# Customization Recipes

Recipes on this page:

- [Add a facet](#add-a-search-facet)
- [Change the CSS](#change-the-css)
- [Removing Responsiveness](#removing-responsiveness)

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
<search:constraint name="Name">
  <search:range type="xs:string" facet="true" collation="http://marklogic.com/collation/codepoint">
    <search:facet-option>limit=5</search:facet-option>
    <search:facet-option>frequency-order</search:facet-option>
    <search:facet-option>descending</search:facet-option>
    <search:element ns="" name="name"/>
  </search:range>
</search:constraint>
```

Then run this to deploy those updated options to the MarkLogic server:

    ./ml local deploy rest

If the index and option are configured correctly, and are populated with some
data, you should see the 'Name' facet on the search page.

## Change the CSS

You have several options for customizing your new project. 

### Use the default look that comes with slush. 

There is no need to change anything if using the default look.

### Use one of the two included designs.

Choose one of the designs and uncomment it from **ui/styles/main.less**. Gulp will pick up 
your change to **ui/styles/main.less** and the design will change immediately in the browser 
after you save. Only uncomment one of the designs. Do not try to use both 
designs simultaneously.

### Strike off on your own.

We suggest you include main.less and uiux.less and add your changes. You
have two ways of managing your edits. You can add your classes to main.less or
you can import an additional less file in main.less. If you create a separate 
file then it is simple to remove your design and get back to plain look.
Add @import "mynewdesign.less" on line 9 or right after the uiux.less import.

Imports do take a toll on the load time in a browser. For that reason, it makes
sense to add edits to the main.less. This varies based on project goals and should 
be monitored and considered when designing. It depends on what you are trying to
accomplish. 

## Removing Responsiveness

### Option one:

Add the following variable to the top of the main.less file. This will change where the site sets the break points so the site will collapse at a smaller dimension.

@container-large-desktop: (1070px + @grid-gutter-width);

### Option two:

These instructions are customized from the Bootstrap site specifically for our slush generated site.

    1. Remove the <meta> from the index.html.

    2. Add a width constraint to the main.less.

        .content .container { width: 450px; }

    3. Remove all the collapsing behavior from the navbar. This is in /root/root.html file.
    
    4. Change all the .col-md-* to .col-xs-* sitewide.