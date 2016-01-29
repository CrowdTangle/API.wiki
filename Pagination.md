### Pagination

An Pagination object offers api endpoints to call for the next or previous pages. The CrowdTangle API simple uses counts and offsets to achieve pagination, so constructing your own pagination urls is simple as well. 

#### Properties

Property | Type | Descriptions
---------|------|-------------
previousPage | string | The api url to call for the previous page, if available. 
nextPage | string | The api url to call for the next page, if available.