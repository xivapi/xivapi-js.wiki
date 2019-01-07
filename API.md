# Initialization
a
## Global Parameters
Used for all requests, can be overridden.

## General Structures
### Info
```
"Info": {
  "Achievements": null,
  "Character": {
    "State": 2,
    "Updated": 1546877725
  }
}
```

TODO: Move state per-request higher up for universal access

State | Value | Information
--- | --- | ---
STATE_NONE | 0 | Content is not on XIVAPI and will not be added via this request.
STATE_ADDING | 1 | Content does not exist on the API and needs adding. The Payload should be empty if this state is provided. It should take 2 minutes or less to add the content.
STATE_CACHED | 2 | Content exists in the system and you're being provided a cached response.
STATE_NOT_FOUND | 3 | Content does not exist on The Lodestone.
STATE_BLACKLIST | 4 | Content has been Blacklisted. No data can be obtained via the API for any application.
STATE_PRIVATE | 5 | Content is private on lodestone, ask the owner to make the content public and then try again!
### Pagination
For calls that support pages (like search, etc) the returned object contains has a `Pagination` element that looks like this:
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