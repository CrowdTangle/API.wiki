## GET /posts

Retrieve a set of posts for the given parameters.

#### Endpoint 

`GET http://api.crowdtangle.com/posts`

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
filterBy | `overperforming` | `overperforming`, `total_interactions`, `date`, `interaction_rate`, `underperforming` | The method by which to filter and order posts.
postTypes | `null` (all) | `photo`, `video`, `link`, `native_video`, `vine`, `youtube`, `tweet`, `status` | The types of post to include. These can be separated by commas to include multiple postTypes.
lists | `0` (i.e. the entire dashboard) | - | The ids of lists or saved searches to retrieve.
endDate | now | - | The latest date at which a post could be posted. Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-dd H:i:s”.
startDate | `null`| - | The earliest date at which a post could be posted. Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-dd H:i:s”. This must be before endDate.
interval | `6 HOUR` | Any valid SQL interval | The interval of time to consider from the endDate. Timeframe and startDate are mutually exclusive. If both are passed, startDate will be preferred.
searchTerm | `null` | Any string | Returns only posts that match this search term.
count | `10` | `1-100` | The number of posts to return.
offset | `0` | `> 0` | The number of posts to offset (generally used for pagination). Pagination links will also be provided in the response.
minInteractions | `0` | `> 0` | If set, will exclude posts with total interactions below this threshold.

## GET /posts/:id