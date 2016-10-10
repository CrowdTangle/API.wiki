## GET /posts/search

*Note: Access to the Search is restricted to a limited set customers and usage requires prior approval by CrowdTangle.*

Retrieve a set of posts for the given parameters and search terms. This endpoint, unlike the main `/posts` endpoint, searches the entire, cross-platform CrowdTangle system of posts. It can be limited by lists and accounts, but by default will search beyond the dashboard the token is associated with.

#### Endpoint 

`GET http://api.crowdtangle.com/posts/search`

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
and | `null` | - | An AND term that is added to the search query. For instance, if your `searchTerm` is 'lebron james, steph curry' and your `and` term is 'GOAT,' the posts must match ('lebron james' AND 'GOAT') OR ('steph curry' AND 'GOAT')
count | `10` | `1-100` | The number of posts to return.
endDate | now | - | The latest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00).
inAccountIds | null | - |A comma-separated list of the IDs of accounts to search within. 
inListIds | null | - | A comma-separated list of the IDs of lists or saved searches to search within. 
minInteractions | `0` | `> 0` | If set, will exclude posts with total interactions below this threshold.
minSubscriberCount | `0` | `> 0` | The minimum number of subscribers an account must have to be included in the search results. 
not | `null` | - | A corollary to `and`, `not` will exclude all posts matching this word. 
notInAccountIds | null | - |A comma-separated list of the IDs of accounts to exclude. This behaves the same as notInListIds, except with specific accounts. 
notInListIds | null | - |  A comma-separated list of the the IDs of lists or saved searches to exclude from results. For instance, if don't want to see news outlet mentions of your search term, 'Lebron James,' you could exclude your sports publishers list.
notInTitle | `null` | - | Exclude all posts whose _account_ title matches this term. E.g. search for "CrowdTangle" but ignore any accounts that include the word "CrowdTangle" to see what other accounts are posting.
offset | `0` | `> 0` | The number of posts to offset (generally used for pagination). Pagination links will also be provided in the response.
platforms | `null` (i.e., all platforms) | facebook, instagram, reddit, twitter, vine, youtube  | The platforms from which to retrieve posts. This value can be comma-separated.
searchTerm | `null` | Any string | Returns only posts that match this search term. Terms AND automatically. Separate with commas for OR, use quotes for phrases. E.g. CrowdTangle API -> AND. CrowdTangle, API -> OR. "CrowdTangle API" -> AND in that exact order.
sortBy | `overperforming` | `date`, `interaction_rate`, `overperforming`, `total_interactions`, `underperforming` | The method by which to filter and order posts.
startDate | `null`| - | The earliest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00). This must be before endDate. Timeframe and startDate are mutually exclusive; if both are passed, startDate will be preferred.
timeframe | `6 HOUR` | Any valid SQL interval (No, we don't pass it through to our database. Don't be silly) | The interval of time to consider from the endDate. Timeframe and startDate are mutually exclusive; if both are passed, startDate will be preferred.
types | `null` (all) | `link`, `native_video`, `photo`, `status`, `tweet`, `video`, `vine`, `youtube` | The type of posts to include. These can be separated by commas to include multiple types.
verifiedOnly | `false` | - | Limit results to verified accounts only. Note, this only applies to platforms that supply information about verified accounts. For instance, this will never return any posts on Vine.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [post objects](https://github.com/CrowdTangle/API/wiki/Post) and a [pagination object](https://github.com/CrowdTangle/API/wiki/Pagination) with URLs for both the next and previous page, if they exist. Below is an example response. 

```
{
  status: 200,
  result: {
    posts: [
      {
        id: 1951774833,
        platform: "Facebook",
        date: "2016-03-17 08:31:26",
        type: "photo",
        message: "Can we get 300 Likes for LeBron James ?!",
        expandedLinks: {
          https: //www.facebook.com/435052573282473/photos/a.435184966602567.1073741828.435052573282473/934939903293735/?type=3: "https://www.facebook.com/435052573282473/photos/a.435184966602567.1073741828.435052573282473/934939903293735/?type=3"
        },
        link: "https://www.facebook.com/435052573282473/photos/a.435184966602567.1073741828.435052573282473/934939903293735/?type=3",
        postUrl: "https://www.facebook.com/435052573282473/posts/934939903293735",
        subscriberCount: 270760,
        score: 1.539484621778886,
        media: [
          {
            type: "photo",
            url: "https://scontent.xx.fbcdn.net/hphotos-xla1/v/t1.0-9/10426728_934939903293735_3740504703489591874_n.jpg?oh=0c3eed0dec21ea653378cbf15aca4297&oe=57544E0D",
            height: 600,
            width: 421,
            full: "https://scontent.xx.fbcdn.net/hphotos-xla1/v/t1.0-9/10426728_934939903293735_3740504703489591874_n.jpg?oh=0c3eed0dec21ea653378cbf15aca4297&oe=57544E0D"
          }
        ],
        statistics: {
          actual: {
            likeCount: 1837,
            shareCount: 11,
            commentCount: 4
          },
          expected: {
            likeCount: 1159,
            shareCount: 35,
            commentCount: 9
          }
        },
        account: {
          id: 55704,
          name: "Lebron James 23",
          profileImage: "https://scontent.xx.fbcdn.net/hprofile-prn2/v/t1.0-1/p50x50/10348534_690303344424060_3074299181358259124_n.jpg?oh=27f1f43d4a12a335d5ac4db46fd38ab4&oe=57907BBE",
          subscriberCount: 270760,
          url: "https://www.facebook.com/435052573282473",
          platform: "Facebook",
          verified: false
        }
      }
    ],
    pagination: {
      nextPage: "https://api.crowdtangle.com/posts/search?token=[your-token-here]&sortBy=overperforming&endDate=2016-03-17T14:00&startDate=2016-03-17T08:00:31&verifiedOnly=true&searchTerm=lebron%20james&count=1&offset=1"
    }
  }
}
```

