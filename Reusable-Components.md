This page describes various drop-in community add-ons available for Slush generated MarkLogic apps:

- [[Front-end|Reusable-Components#Front-end]]
  - [[Analytics Dashboard (ml-analytics-dashboard-ng)|Reusable-Components#analytics-dashboard-ml-analytics-dashboard-ng]]
  - [[D3-cloud (d3-cloud-ng)|Reusable Components#d3-cloud-d3-cloud-ng]]
  - [[Document Management (ml-document-management-ng)|Reusable Components#document-management-ml-document-management-ng]]
  - [[Esri Maps (ml-esri-maps-ng)|Reusable Components#esri-maps-ml-esri-maps-ng]]
  - [[File Upload (ml-uploader)|Reusable Components#file-upload-ml-uploader]]
  - [[Google Maps (ml-google-maps-ng)|Reusable Components#google-maps-ml-google-maps-ng]]
  - [[HighCharts (ml-highcharts-ng)|Reusable Components#highcharts-ml-highcharts-ng]]
  - [[Histogram (ml-histogram-ng)|Reusable Components#histogram-ml-histogram-ng]]
  - [[Lodlive (ml-lodlive-ng)|Reusable Components#lodlive-ml-lodlive-ng]]
  - [[OpenLayers Maps (ml-ol-maps-ng)|Reusable Components#openlayers-maps-ml-ol-maps-ng]]
  - [[Search Admin (ml-search-admin-ng)|Reusable Components#search-admin-ml-search-admin-ng]]
  - [[Synonyms (ml-synonyms-ng)|Reusable Components#synonyms-ml-synonyms-ng]]
  - [[View Files (view-file-ng)|Reusable Components#view-files-view-file-ng]]
  - [[VisJS Graph Visualization (ml-visjs-graph-ng)|Reusable Components#visjs-graph-visualization-ml-visjs-graph-ng]]
- [[Back-end|Reusable Components#Back-end]]
  - [[doc-count-udf|Reusable Components#doc-count-udf]]
  - [[excel-lib|Reusable Components#excel-lib]]
  - [[ml-constraints|Reusable Components#ml-constraints]]
  - [[ml-decorators|Reusable Components#ml-decorators]]
  - [[ml-datetime|Reusable Components#ml-datetime]]
  - [[ml-github-api|Reusable Components#ml-github-api]]
  - [[ml-google-geocode|Reusable Components#ml-google-geocode]]
  - [[ml-open-calais|Reusable Components#ml-open-calais]]
  - [[ml-snippeting|Reusable Components#ml-snippeting]]
  - [[ml-unique|Reusable Components#ml-unique]]
  - [[triple-range-constraint|Reusable Components#triple-range-constraint]]

Also consider browsing [Github-Search](http://github-search.demo.marklogic.com/) for additional resources.

## Front-end

### Analytics Dashboard (ml-analytics-dashboard-ng)
The Analytics Dashboard is a reporting service that allows your users to easily create and share BI-style reports in minutes from a MarkLogic database.

[ml-analytics-dashboard-ng](https://github.com/patrickmcelwee/ml-analytics-dashboard-ng)

### D3-cloud (d3-cloud-ng)
AngularJS directive for showing a tag cloud using D3.js.  

[d3-cloud-ng](http://grtjn.github.io/d3-cloud-ng/)

### Document Management (ml-document-management-ng)
Add a MarkLogic document explorer view to your AngularJS application. It also makes use of the MarkLogic DLS libraries for retaining versions of a file. 

[ml-document-management-ng](https://github.com/ryanjdew/ml-document-management)

### Esri Maps (ml-esri-maps-ng)
AngularJS directives with Esri Maps integration for use with MarkLogic REST-api.  

[ml-esri-maps-ng](http://daveegrant.github.io/ml-esri-maps-ng/)

### File Upload (ml-uploader)
Directive for uploading multiple files to the /v1/documents endpoint in MarkLogic. Creates HTML elements for drag and drop upload as well as the option to use a file chooser. Can be installed via bower. No other back end code needed.  

[ml-uploader](https://github.com/ryanjdew/ml-uploader)  

### Google Maps (ml-google-maps-ng)
AngularJS directives with Google Maps integration for use with MarkLogic REST-api.  

[ml-google-maps-ng](http://grtjn.github.io/ml-google-maps-ng)

### HighCharts (ml-highcharts-ng)
Directive for using HighCharts with mlSearch. The charts can be used in response to searching and faceting, or a specific structured query can be bound to a chart.

[ml-highcharts-ng](https://github.com/ryanjdew/ml-highcharts-ng)  
[Instructions for Slush](https://github.com/marklogic/slush-marklogic-node/issues/167#issuecomment-140533626)

### Histogram (ml-histogram-ng)
Directive for showing Histogram on top of (dynamically bucketed) date facets. Designed to work with output from [[ml-constraints|Reusable Components#ml-constraints]].

[ml-histogram-ng](https://grtjn.github.io/ml-histogram-ng)  

### Lodlive (ml-lodlive-ng)
LodLive project provides a demonstration of the use of Linked Data standards (RDF, SPARQL) to browse RDF resources. The application aims to spread linked data principles using a simple and friendly interface with reusable techniques.

[ml-lodlive-ng](https://grtjn.github.io/ml-lodlive-ng)

### OpenLayers Maps (ml-ol-maps-ng)
AngularJS directives with OpenLayers Maps integration for use with MarkLogic REST-api.

[ml-ol-maps-ng](http://daveegrant.github.io/ml-ol-maps-ng/)

### Search Admin (ml-search-admin-ng)
Angular directives for editing marklogic search options.

[ml-search-admin-ng](https://github.com/ryanjdew/ml-search-admin-ng)

### Synonyms (ml-synonyms-ng)
Angular directive and service for handling search term synonyms for use with MarkLogic REST-api.

[ml-synonyms-ng](https://github.com/grtjn/ml-synonyms-ng)

### View Files (view-file-ng)
Angular directive for previewing files. Integrates a.o. highlighjs, videogular, ng-json-explorer, and x2js for viewing a.o. audio, html, json, pdf, text, video, and xml.

[view-file-ng](https://grtjn.github.io/view-file-ng)

### VisJS Graph Visualization (ml-visjs-graph-ng)
Easily generate a graph visualization for triples stored in MarkLogic, based on the VisJS Network library.

[ml-visjs-graph-ng](https://github.com/patrickmcelwee/ml-visjs-graph-ng)

## Back-end

### doc-count-udf
A MarkLogic User Defined aggregation Function for accumulating elem/attr frequencies per uri.

[doc-count-udf](https://github.com/grtjn/doc-count-udf)

### excel-lib
Allows for the generation of Microsoft excel (.xlsx) files.. Can be installed via [MLPM](http://registry.demo.marklogic.com/).

[excel-lib](https://github.com/Audarth/excel-lib)

### ml-constraints
Code for some advanced custom facets that support for instance mlHistogram. Can be installed via [MLPM](http://registry.demo.marklogic.com/).

[ml-constraints](https://github.com/grtjn/ml-constraints)

### ml-datetime
MarkLogic library with various date/time related functions. Parsers various compact, as well as written date/time patterns. It also includes some other helper functions, such as epoch to date/time and vice versa.

[ml-datetime](https://github.com/grtjn/ml-datetime)

### ml-decorators
Custom MarkLogic result decorator functions.

[ml-decorators](https://github.com/grtjn/ml-decorators)

### ml-github-api
MarkLogic library for querying the Github API.

[ml-github-api](https://github.com/grtjn/ml-github-api)

### ml-google-geocode
MarkLogic XQuery library for calling Google's geocoding endpoint.

[ml-google-geocode](https://github.com/grtjn/ml-google-geocode)

### ml-open-calais
MarkLogic XQuery library for using Thomson Reuters Open Calais™ API.

[ml-open-calais](https://github.com/grtjn/ml-open-calais)

### ml-snippeting
Custom MarkLogic snippeting functions.

[ml-snippeting](https://github.com/grtjn/ml-snippeting)

### ml-unique
MarkLogic library for generating unique database URIs and IDs.

[ml-unique](https://github.com/grtjn/ml-unique)

### triple-range-constraint
Provides a module to easily create a MarkLogic custom constraint using a triple-range-query. This is helpful when composing a structured query. Can be installed via [MLPM](http://registry.demo.marklogic.com/).

[triple-range-constraint](https://github.com/patrickmcelwee/triple-range-constraint)
