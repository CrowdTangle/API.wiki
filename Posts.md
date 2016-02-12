## GET /posts

Retrieve a set of posts for the given parameters.

#### Endpoint 

`GET http://api.crowdtangle.com/posts`

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
count | `10` | `1-100` | The number of posts to return.
endDate | now | - | The latest date at which a post could be posted. Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-ddThh:mm:ss”.
listIds | null (i.e. the entire dashboard) | - | The IDs of lists or saved searches to retrieve. These can be separated by commas to include multiple lists.
minInteractions | `0` | `> 0` | If set, will exclude posts with total interactions below this threshold.
offset | `0` | `> 0` | The number of posts to offset (generally used for pagination). Pagination links will also be provided in the response.
searchTerm | `null` | Any string | Returns only posts that match this search term. Terms AND automatically. Separate with commas for OR, use quotes for phrases. E.g. CrowdTangle API -> AND. CrowdTangle, API -> OR. "CrowdTangle API" -> AND in that exact order.
sortBy | `overperforming` | `date`, `interaction_rate`, `overperforming`, `total_interactions`, `underperforming` | The method by which to filter and order posts.
startDate | `null`| - | The earliest date at which a post could be posted. Timezone is UTC. Format is “yyyy-mm-dd” or “yyyy-mm-ddThh:mm:ss”. This must be before endDate. Timeframe and startDate are mutually exclusive. If both are passed, startDate will be preferred.
timeframe | `6 HOUR` | Any valid SQL interval (No, we don't pass it through to our database. Don't be silly) | The interval of time to consider from the endDate. Timeframe and startDate are mutually exclusive. If both are passed, startDate will be preferred.
types | `null` (all) | `link`, `native_video`, `photo`, `status`, `tweet`, `video`, `vine`, `youtube` | The types of post to include. These can be separated by commas to include multiple types.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [post objects](https://github.com/CrowdTangle/API/wiki/Post) and a [pagination object](https://github.com/CrowdTangle/API/wiki/Pagination) with URLs for both the next and previous page, if they exist. Below is an example response. 

```
{
  "status": 200,
  "result": {
    "posts": [
      {
        "id": 13858,
        "platform": "Facebook",
        "date": "2016-01-23 13:30:00",
        "type": "native_video",
        "message": "I will be the greatest job-producing president in American history. #MakeAmericaGreatAgain #Trump2016",
        "postUrl": "https://www.facebook.com/DonaldTrump/posts/10156559989840725",
        "subscriberCount": 5217848,
        "score": 574.8846153846154,
        "media": [
          {
            "type": "video",
            "url": "https://scontent.xx.fbcdn.net/hads-xfa1/v/t42.1790-4/12613138_178430599182952_2139628805_n.mp4?efg=eyJ2ZW5jb2RlX3RhZyI6InN2ZV9zZCJ9&oh=c98816c4647c3739e63f533d8b600fd9&oe=56A84489",
            "height": 0,
            "width": 0
          },
          {
            "type": "photo",
            "url": "https://scontent.xx.fbcdn.net/hvthumb-xap1/v/t15.0-10/s720x720/12402597_542094965966431_1238448393_n.jpg?oh=962c6328ba801f0328f183955b12774c&oe=5735CDC6",
            "height": 405,
            "width": 720,
            "full": "https://scontent.xx.fbcdn.net/hvthumb-xap1/v/t15.0-10/s720x720/12402597_542094965966431_1238448393_n.jpg?oh=962c6328ba801f0328f183955b12774c&oe=5735CDC6"
          }
        ],
        "statistics": {
          "likeCount": 102326,
          "shareCount": 14947,
          "commentCount": 7754
        },
        "account": {
          "id": 8,
          "name": "Donald J. Trump",
          "handle": "DonaldTrump",
          "profileImage": "https://scontent.xx.fbcdn.net/hprofile-xfa1/v/t1.0-1/p50x50/557493_10151443611110725_645976657_n.jpg?oh=c8e12131eaba8cc097e0b6ad9b45cdaf&oe=571205D4",
          "subscriberCount": 5217848,
          "url": "//www.facebook.com/153080620724",
          "verified": true
        }
      },
      {
        "id": 14183,
        "platform": "Facebook",
        "date": "2016-01-23 00:42:18",
        "type": "native_video",
        "message": "Yesterday, the Washington Post exposed my \"criminal\" past. Here's what they didn't find:",
        "postUrl": "https://www.facebook.com/MarcoRubio/posts/10153862675872708",
        "subscriberCount": 1180800,
        "score": 318,
        "media": [
          {
            "type": "video",
            "url": "https://video.xx.fbcdn.net/hvideo-xft1/v/t42.1790-2/12619362_1857669961125962_120529784_n.mp4?efg=eyJybHIiOjMwMCwicmxhIjo1MTIsInZlbmNvZGVfdGFnIjoic3ZlX3NkIn0%3D&rl=300&vabr=118&oh=dba7756afb076d35c32532b22f8bb123&oe=56A87778",
            "height": 0,
            "width": 0
          },
          {
            "type": "photo",
            "url": "https://scontent.xx.fbcdn.net/hvthumb-xtp1/v/t15.0-10/s720x720/12514627_944015212313503_226706176_n.jpg?oh=46b229d9536616033cfdd2918c092497&oe=57005C0C",
            "height": 405,
            "width": 720,
            "full": "https://scontent.xx.fbcdn.net/hvthumb-xtp1/v/t15.0-10/s720x720/12514627_944015212313503_226706176_n.jpg?oh=46b229d9536616033cfdd2918c092497&oe=57005C0C"
          }
        ],
        "statistics": {
          "likeCount": 2440,
          "shareCount": 636,
          "commentCount": 241
        },
        "account": {
          "id": 16,
          "name": "Marco Rubio",
          "handle": "MarcoRubio",
          "profileImage": "https://scontent.xx.fbcdn.net/hprofile-xaf1/v/t1.0-1/p50x50/11128853_10153192161317708_8351891587413733340_n.jpg?oh=ac4531851a981123d63256ce38bef530&oe=57136C37",
          "subscriberCount": 1180800,
          "url": "//www.facebook.com/58736997707",
          "verified": true
        }
      }
    ],
    "pagination": {
      "nextPage": "localhost:8080/spur/posts?token=FdCb9kOTCMfGFPM9mvASuhDb5o57xZ22cCS9SNNr&filterBy=overperforming&endDate=2016-01-29T16:40&startDate=2016-01-22T16:40:29&lists=5&count=10&offset=10"
    }
  }
}
```

## GET /posts/:id

Retrieves a specific post.

#### Endpoint 

`GET http://api.crowdtangle.com/posts/:id`

#### Parameters

Parameter | Description
----------|-------------
id | The ID of the post


#### Response

The response contains a status code and a result. The result is an array of posts containing a single [post](https://github.com/CrowdTangle/API/wiki/Post).

```
{
  "status": 200,
  "result": {
    "id": 16009,
    "platform": "Facebook",
    "date": "2016-01-29 01:10:44",
    "type": "native_video",
    "message": "Draymond Green held back tears after All-Star selection to avoid becoming a meme.",
    "postUrl": "https://www.facebook.com/bleacherreport/posts/10153775528596006",
    "subscriberCount": 4186549,
    "score": 0,
    "media": [
      {
        "type": "video",
        "url": "https://video.xx.fbcdn.net/hvideo-xpf1/v/t42.1790-2/12658204_463476057177261_45368231_n.mp4?efg=eyJ2ZW5jb2RlX3RhZyI6InN2ZV9zZCJ9&rl=300&vabr=112&oh=36913a6df17d0b4bb4dc32ab5ca29a1c&oe=56AE8052",
        "height": 0,
        "width": 0
      },
      {
        "type": "photo",
        "url": "https://scontent.xx.fbcdn.net/hvthumb-xfp1/v/t15.0-10/12474672_422368541305382_1291183026_n.jpg?oh=af55060eff755aa500dca861bc8c3f08&oe=57347C27",
        "height": 360,
        "width": 640,
        "full": "https://scontent.xx.fbcdn.net/hvthumb-xfp1/v/t15.0-10/12474672_422368541305382_1291183026_n.jpg?oh=af55060eff755aa500dca861bc8c3f08&oe=57347C27"
      }
    ],
    "statistics": {
      "likeCount": 4577,
      "shareCount": 382,
      "commentCount": 140
    },
    "account": {
      "id": 41,
      "name": "Bleacher Report",
      "handle": "bleacherreport",
      "profileImage": "https://scontent.xx.fbcdn.net/hprofile-xfa1/v/t1.0-1/p50x50/1901742_10151938867086006_1282841025_n.png?oh=ac588e97433879fa491df58bcc097934&oe=573EC6C1",
      "subscriberCount": 4186549,
      "url": "//www.facebook.com/7331091005",
      "verified": true
    }
  }
}
``` 



