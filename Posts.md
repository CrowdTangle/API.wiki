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

## GET /posts/:id

Retrieves a specific post.

#### Endpoint 

`GET http://api.crowdtangle.com/posts/:id`

Parameter | Description
----------|-------------
id | The id of the post


#### Response

The response contains a status code and a result. The result is a single [post object](https://github.com/CrowdTangle/API/wiki/Post).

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



