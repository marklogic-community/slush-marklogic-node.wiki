This page describes various drop-in community add-ons available for Slush generated MarkLogic apps:

- [[Front-end|Community-Add-Ons#Front-end]]
  - [[D3-cloud|Community-Add-Ons#D3-cloud]]
  - [[Esri Maps|Community-Add-Ons#Esri-Maps]]
  - [[Google Maps|Community-Add-Ons#Google-Maps]]
  - [[HighCharts|Community-Add-Ons#HighCharts]]
  - [[Lodlive|Community-Add-Ons#Lodlive]]
  - [[mlUploader|Community-Add-Ons#mlUploader]]
  - [[ml-highcharts-ng|Community-Add-Ons#ml-highcharts-ng]]
  - [[ml-analytics-dashboard-ng|Community-Add-Ons#ml-analytics-dashboard-ng]]
- [[Back-end|Community-Add-Ons#Back-end]]
  - [[ml-constraints|Community-Add-Ons#ml-constraints]]
  - [[excel-lib|Community-Add-Ons#excel-lib]]

## Front-end

### D3-cloud
AngularJS directive for showing a tag cloud using D3.js.  
[d3-cloud-ng](http://grtjn.github.io/d3-cloud-ng/)

### Esri Maps
AngularJS directives with Esri Maps integration for use with MarkLogic REST-api.  
[ml-esri-maps-ng](http://daveegrant.github.io/ml-esri-maps-ng/)

### Google Maps
AngularJS directives with Google Maps integration for use with MarkLogic REST-api.  
[ml-google-maps-ng](http://grtjn.github.io/ml-google-maps-ng)

### HighCharts
Interactive JavaScript charts for your web pages.  
[ml-highcharts-ng](https://github.com/ryanjdew/ml-highcharts-ng)  
[Instructions for Slush](https://github.com/marklogic/slush-marklogic-node/issues/167#issuecomment-140533626)

### Lodlive
LodLive project provides a demonstration of the use of Linked Data standards (RDF, SPARQL) to browse RDF resources. The application aims to spread linked data principles using a simple and friendly interface with reusable techniques.

[ml-lodlive-ng](http://grtjn.github.io/ml-lodlive-ng)

### mlUploader
Directive for uploading multiple files to the /v1/documents endpoint in MarkLogic. Creates HTML elements for drag and drop upload as well as the option to use a file chooser. Can be installed via bower. No other back end code needed.  
[ml-uploader](https://github.com/ryanjdew/ml-uploader)  

### ml-highcharts-ng
Directive for using HighCharts with mlSearch. The charts can be used in response to searching and faceting, or a specific structured query can be bound to a chart.  
[ml-highcharts-ng](https://github.com/ryanjdew/ml-highcharts-ng)  

### ml-analytics-dashboard-ng
The Analytics Dashboard is a reporting service that allows your users to easily create and share BI-style reports in minutes from a MarkLogic database.
[ml-analytics-dashboard-ng](https://github.com/patrickmcelwee/ml-analytics-dashboard-ng)

## Back-end

### ml-constraints
Code for some advanced custom facets that support for instance mlHistogram. Can be installed via [MLPM](http://registry.demo.marklogic.com/). [ml-constraints](https://github.com/grtjn/ml-constraints)

### excel-lib
Allows for the generation of Microsoft excel (.xlsx) files.. Can be installed via [MLPM](http://registry.demo.marklogic.com/). [excel-lib](https://github.com/Audarth/excel-lib)