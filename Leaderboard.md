## GET /leaderboard

Retrieves leaderboard data for a certain list or set of accounts. 

#### Endpoint 

`GET http://api.crowdtangle.com/leaderboard`

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
listId | 0 (i.e. the entire dashboard) | The list of the leaderboard to retrieve. This and accountIds are mutually exclusive. 
accountIds | - | - | A list of accountIds to retrieve leaderboard data for. If both are sent, accountIds will be preferred. These should be provided comma-separated. 
endDate | now | - | - | The latest date at which a post could be posted. Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-dd H:i:s”.
startDate | One day earlier than `endDate` | - | The earliest date at which a post could be posted. Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-dd H:i:s”. This must be before endDate.
count | `50` | `1-100` | The number of posts to return.
offset | `0` | `> 0` | The number of posts to offset (generally used for pagination). Pagination links will also be provided in the response.
sort | totalInteractions | `totalInteractions`, `interactionRate` | The method by which the accountStatistics are sorted. 
order | asc | `asc` or `desc` | the order of the sort.