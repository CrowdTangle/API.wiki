## GET /leaderboard

Retrieves leaderboard data for a certain list or set of accounts. 

#### Endpoint 

`GET http://api.crowdtangle.com/leaderboard`

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
accountIds | - | - | A list of CrowdTangle accountIds to retrieve leaderboard data for. These should be provided comma-separated. This and listId are mutually exclusive; if both are sent, accountIds will be preferred.
count | `50` | `1-100` | The number of [AccountStatistics](https://github.com/CrowdTangle/API/wiki/AccountStatistics) to return.
endDate | now | - | The endDate of the leaderboard range.  Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00).
listId | 0 (i.e. the entire dashboard) | - | The list of the leaderboard to retrieve. This and accountIds are mutually exclusive; if both are sent, accountIds will be preferred.
offset | `0` | `> 0` | The number of rows to offset (generally used for pagination). Pagination links will also be provided in the response.
orderBy | desc | `asc` or `desc` | the order of the sort.
sortBy | totalInteractionCount | `total_interactions`, `interaction_rate` | The method by which the accountStatistics are sorted. 
startDate | One day earlier than `endDate` | - | The startDate of the leaderboard rage. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00). This must be before endDate.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [accountStatistics objects](https://github.com/CrowdTangle/API/wiki/AccountStatistics) and a [pagination object](https://github.com/CrowdTangle/API/wiki/Pagination) with URLs for both the next and previous pages, if they exist. Below is an example response. 

```
{
  "status": 200,
  "result": {
    "accountStatistics": [
      {
        "account": {
          "id": 4991,
          "name": "The Gregory Brothers",
          "handle": "gregorybrothers",
          "profileImage": "https://scontent.xx.fbcdn.net/hprofile-xpa1/v/t1.0-1/p50x50/941740_10151612443924284_2129698880_n.jpg?oh=92f384e2853bda529f23763f45262a15&oe=573309A9",
          "subscriberCount": 157691,
          "url": "https://www.facebook.com/46060559283",
          "platform": "Facebook",
          "verified": true
        },
        "summary": {
          "shareCount": 503,
          "totalInteractionCount": 1476,
          "postCount": 2,
          "interactionRate": 0.46836029472428303,
          "likeCount": 889,
          "commentCount": 84
        },
        "breakdown": {
          "native_video": {
            "shareCount": 499,
            "totalInteractionCount": 1322,
            "postCount": 1,
            "interactionRate": 0.83898687,
            "likeCount": 749,
            "commentCount": 74
          },
          "photo": {
            "shareCount": 4,
            "totalInteractionCount": 154,
            "postCount": 1,
            "interactionRate": 0.09774799,
            "likeCount": 140,
            "commentCount": 10
          }
        },
        "subscriberData": {
          "initialCount": 157566,
          "finalCount": 157691
        }
      }
    ],
    "pagination": {
      "previousPage": "https://api.crowdtangle.com/leaderboard?token=[your-token-here]&startDate=2016-02-10&order=desc&sort=total_interactions&count=1&listId=28763&offset=6"
    }
  }
}
```