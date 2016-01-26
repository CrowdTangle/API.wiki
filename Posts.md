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

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [post objects](https://github.com/CrowdTangle/API/wiki/Post) and a [pagination object](https://github.com/CrowdTangle/API/wiki/Pagination) with URLs for both the next and previous page, if they exist. Below is an example response. 

```
{
  "status": 200,
  "result": {
    "posts": [
      {
        "id": 11137,
        "platform": "Facebook",
        "date": "2015-10-01 02:30:00",
        "type": "link",
        "caption": "azcardinals.com",
        "message": "#AZCardinals Notes: Mike Iupati would help against menacing front; a pick party for the secondary; Ellington progressing. #STLvsAZ",
        "postUrl": "https://www.facebook.com/arizonacardinals/posts/10153632012232298",
        "subscriberCount": 1166650,
        "score": 1.0606973740852346,
        "media": [
          {
            "type": "photo",
            "url": "https://external.xx.fbcdn.net/safe_image.php?d=AQBsqAtnIABVJ42Z&w=130&h=130&url=http%3A%2F%2Fwww.azcardinals.com%2Fassets%2Fimages%2Fimported%2FARI%2Fphotos%2Farticle%2FMainSeptember2015%2FOLineNotesMAIN.jpg&cfs=1",
            "height": 130,
            "width": 130,
            "full": "https://external.xx.fbcdn.net/safe_image.php?d=AQBRXH06R764hmIz&url=http%3A%2F%2Fwww.azcardinals.com%2Fassets%2Fimages%2Fimported%2FARI%2Fphotos%2Farticle%2FMainSeptember2015%2FOLineNotesMAIN.jpg"
          }
        ],
        "statistics": [
          {
            "name": "Likes",
            "value": 1612
          },
          {
            "name": "Shares",
            "value": 57
          },
          {
            "name": "Comments",
            "value": 23
          }
        ],
        "account": {
          "id": 39212,
          "name": "Arizona Cardinals",
          "handle": "arizonacardinals",
          "profileImage": "https://fbcdn-profile-a.akamaihd.net/hprofile-ak-xaf1/v/t1.0-1/p50x50/1011133_10151649934247298_362470944_n.png?oh=263ab9914c41361b871748b44c96c36c&oe=563CE7C2&__gda__=1451133135_80ebb6dd6ae13868fd63d6a68caf08a0",
          "subscriberCount": 1166650,
          "url": "//www.facebook.com/102042542297",
          "verified": true
        }
      }
    ],
    "pagination": {
      "nextPage": "https://api.crowdtangle.com/posts?filterBy=overperforming&endDate=2015-10-01%2021:00:00&timeframe=24%20HOUR&lists=2601,738&count=10&offset=10"
    }
  }
}
```

## GET /posts/:id