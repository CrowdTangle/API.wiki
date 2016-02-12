## GET /leaderboard

Retrieves leaderboard data for a certain list or set of accounts. 

#### Endpoint 

`GET http://api.crowdtangle.com/leaderboard`

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
accountIds | - | - | A list of CrowdTangle accountIds to retrieve leaderboard data for. If both are sent, accountIds will be preferred. These should be provided comma-separated. 
count | `50` | `1-100` | The number of [AccountStatistics](https://github.com/CrowdTangle/API/wiki/AccountStatistics) to return.
endDate | now | - | The endDate of the leaderboard range.  Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-ddThh:mm:ss”.
listId | 0 (i.e. the entire dashboard) | - | The list of the leaderboard to retrieve. This and accountIds are mutually exclusive. If both are sent, accountIds will be preferred.
offset | `0` | `> 0` | The number of rows to offset (generally used for pagination). Pagination links will also be provided in the response.
orderBy | desc | `asc` or `desc` | the order of the sort.
sortBy | totalInteractionCount | `totalInteractionCount`, `interactionRate` | The method by which the accountStatistics are sorted. 
startDate | One day earlier than `endDate` | - | The startDate of the leaderboard rage. Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-ddThh:mm:ss”. This must be before endDate.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [accountStatistics objects](https://github.com/CrowdTangle/API/wiki/AccountStatistics) and a [pagination object](https://github.com/CrowdTangle/API/wiki/Pagination) with URLs for both the next and previous pages, if they exist. Below is an example response. 

```
{
  "status": 200,
  "result": {
    "accountStatistics": [
      {
        "account": {
          "id": 10,
          "name": "Jim Webb",
          "handle": "IHeardMyCountryCalling",
          "profileImage": "https://scontent.xx.fbcdn.net/hprofile-xaf1/v/t1.0-1/c0.0.50.50/p50x50/10298910_238927766297150_6590274225174117876_n.jpg?oh=fceade0a92f0466796487510df33b65e&oe=57039BE3",
          "subscriberCount": 45911,
          "url": "//www.facebook.com/232634213593172",
          "verified": true
        },
        "summary": {
          "shareCount": 2252,
          "totalInteractionCount": 11983,
          "postCount": 7,
          "interactionRate": 3.7267757182374592,
          "likeCount": 8887,
          "commentCount": 844
        },
        "breakdown": {
          "native_video": {
            "shareCount": 127,
            "totalInteractionCount": 609,
            "postCount": 1,
            "interactionRate": 1.32647949,
            "likeCount": 448,
            "commentCount": 34
          },
          "link": {
            "shareCount": 992,
            "totalInteractionCount": 4518,
            "postCount": 2,
            "interactionRate": 4.92038945,
            "likeCount": 3156,
            "commentCount": 370
          },
          "photo": {
            "shareCount": 1037,
            "totalInteractionCount": 4983,
            "postCount": 3,
            "interactionRate": 3.6205506,
            "likeCount": 3560,
            "commentCount": 386
          },
          "status": {
            "shareCount": 96,
            "totalInteractionCount": 1873,
            "postCount": 1,
            "interactionRate": 4.07963233,
            "likeCount": 1723,
            "commentCount": 54
          }
        },
        "subscriberData": {
          "initialCount": 44121,
          "finalCount": 45911
        }
      }
    ],
    "pagination": {
      "nextPage": "localhost:8080/spur/leaderboard?token=FdCb9kOTCMfGFPM9mvASuhDb5o57xZ22cCS9SNNr&startDate=2016-01-01&order=desc&sort=interactionRate&count=1&listId=5&offset=1"
    }
  }
}
```