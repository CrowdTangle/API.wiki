## GET /links

Retrieve a set of posts matching a certain link. This will return up to 100 posts. 

#### Endpoint 

`GET http://api.crowdtangle.com/links`

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
count | 100 | 1 - 100 | The number of posts to return.
endDate | now | - | The latest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd”.
link | `null` | - | The link to query by. Required.
includeSummary | `false` | `true`, `false` | Adds a "summary" section with AccountStatistics for each platform that has posted this link. It will look beyond the count requested to summarize across the time searched. Requires a value for startDate.
offset | 0 | >= 0 | The number of posts to offset (generally used for pagination). Pagination links will also be provided in the response.
platforms | `null` (i.e., all platforms) | `facebook`, `instagram`, `reddit`, `twitter`, `vine`, `youtube`  | The platforms from which to retrieve links. This value can be comma-separated.
startDate | If sorting by `date`, the first of the prior month. If sorting by `total_interactions`, forever ago. | - | The earliest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00).
sortBy | `date` | `total_interactions` | The method by which to order posts (defaults to the most recent).
#### Response

This returns the same response as [/posts](https://github.com/CrowdTangle/API/wiki/Posts). There is no option for pagination on a links request. 