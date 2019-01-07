# Initialization
a
## Global Parameters
Used for all requests, can be overridden.

## General Structures
### Pagination
For calls that support pages (like search, etc) the returned object always has a `Pagination` element that looks like this:
```
"Pagination": {
    "Page": 1,             //current page
    "PageNext": 2,         //next page, if applicable
    "PagePrevious": null,  //previous page, if applicable
    "PageTotal": 12,       //total number of pages
    "Results": 100,        //number of results in this page
    "ResultsPerPage": 100, //number of results per page
    "ResultsTotal": 1168   //total number of results
}
```