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

### Use one of the default themes that comes with version 1.1.1. 

In this release, there are now four templates to choose from the setup prompts. 
If you know what kind of site you would like, you can skip right to that choice in 
the menu list. If you do not know, the generator will ask a couple of questions and 
pick a template for you.

### Default design

This is the same design as the first release. It does have a couple color variants
to choose from: Admin, Blue and MLU. Choose one and uncomment it from **ui/styles/main.less**. Gulp will pick up your change to **ui/styles/main.less** and the design will 
change immediately in the browser after you save. Only uncomment one of the designs. Do 
not try to use both designs simultaneously.

### 3-Columns

This design is for a document heavy or semantic based site. 

#### Customizing tips

- The main focus content area is the center. Facets should go to the left panel and 
the right panel is supplementary to the content well. Common uses for the right panel
would be suggested terms, similar content or a small map.
- Google or Esri maps can be added to the right column for support. You must have data 
and end points to support it and you can display pins based on that.
- The user profile area will need customization. The profile is still in a two column
structure so please review it to make sure it fits your needs.

### Dashboard

Dashboard is based on [AdminLTE](https://almsaeedstudio.com/), a free Bootstrap 
template. There are many more features that have not been wired up but are available 
to use on this template and that documentation is available [here](https://almsaeedstudio.com/themes/AdminLTE/documentation/index.html).
If  you like something in the AdminLTE, it should be pretty easy to add in.

#### Customizing tips

- There are multiple color themes to use choose from. All you need to do is to change
 the class on the body tag on the ui/index.html page. Look at the table of colors to 
 get the class names.
- Unique to this template, we created a navigation directive to drive the left 
navigation. The top is global and the left is per area. The navigation directive has a
service; look at routes.js for NavLabel to see how it is set up. For example, you might 
want to have sub pages that only appear when you are on the profile section, such as 
administrative tasks.

### Map

The map template needs coordinates in the content.

#### Customizing tips

- This uses Google map out of the box but it could be changed out for an Esri map if
necessary. You would need to review the directives and change those accordingly.

### Strike off on your own.

If you want a completely different design, we suggest you pick one of the designs
closest to what you want and then start customizing in the main.less file.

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