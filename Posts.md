## GET /posts

Retrieve a set of posts for the given parameters.

#### Endpoint 

`GET https://api.crowdtangle.com/posts`

#### Calculating the number of responses

To calculate the number of responses you'll get for each query, request activation of the hitCount setting [here](https://www.facebook.com/help/contact/908993259530156). Once it's activated, make the query with your full date ranges and `count = 0`. This will return the total number of matches for the search within your date range as a hitCount property.  

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
brandedContent | `no_filter` e.g. all| `as_publisher`, `as_marketer`, `exclude`, `no_filter` | Limits to or excludes posts that have been marked as Branded Content, either as Publisher or Marketer.
count | `10` | `1-100` | The number of posts to return.
endDate | now | - | The latest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00).
includeHistory | `null` (does not include) | `true` | Includes timestep data for growth of each post returned.
language | `null` (all languages) | [2-character Locale code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) | Exceptions: Some languages require more than two characters: Chinese (Simplified) is zh-CN and Chinese (Traditional) is zh-TW.
listIds | `null` (i.e. the entire dashboard) | - | The IDs of lists or saved searches to retrieve. These can be separated by commas to include multiple lists.
minInteractions | `0` | `> 0` | If set, will exclude posts with total interactions below this threshold.
offset | `0` | `> 0` | The number of posts to offset (generally used for pagination). Pagination links will also be provided in the response.
pageAdminTopCountry | `null` | [2-character country code](https://en.m.wikipedia.org/wiki/List_of_ISO_3166_country_codes#Current_ISO_3166_country_codes) | Limits to posts for which the account has the pageAdminTopCountry matching the parameter setting. 
searchTerm | `null` | Any string | Returns only posts that match this search term. Terms AND automatically. Separate with commas for OR, use quotes for phrases. E.g. CrowdTangle API -> AND. CrowdTangle, API -> OR. "CrowdTangle API" -> AND in that exact order. You can also use traditional Boolean search with this parameter.
sortBy | `overperforming` | `date`, `interaction_rate`, `overperforming`, `total_interactions`, `underperforming` | The method by which to filter and order posts.
startDate | `null`| - | The earliest date at which a post could be posted. Time zone is UTC. Format is “yyyy-mm-ddThh:mm:ss” or “yyyy-mm-dd” (defaults to time 00:00:00). This must be before endDate. Timeframe and startDate are mutually exclusive; if both are passed, startDate will be preferred.
timeframe | `6 HOUR` | Any valid SQL interval (No, we don't pass it through to our database. Don't be silly) | The interval of time to consider from the endDate. Timeframe and startDate are mutually exclusive; if both are passed, startDate will be preferred. Depending on the number of posts, longer timeframes may not return within the timeout window. If you get a 504, try shortening your timeframe.
types | `null` (all) | `episode`, `extra_clip`, `link`, `live_video`, `live_video_complete`, `live_video_scheduled`, `native_video`, `photo`, `status`, `trailer`, `video`, `vine`, `youtube` | The types of post to include. These can be separated by commas to include multiple types. If you want all live videos (whether currently or formerly live), be sure to include both live_video and live_video_complete. The "video" type does not mean all videos, it refers to videos that aren't native_video or youtube (e.g. a video on Vimeo).
Verified | `no_filter` (all) | `only`, `exclude`, `no_filter` | Limits to posts where the account has the verified setting matching the input. This is in addition to the current verifiedOnly parameter. If both are included, Verified will supersede verifiedOnly. 
weightAngry, weightComment, weightHaha, weightLike, weightLove, weightRepost, weightSad, weightShare, weightUpvote, weightView, weightWow | 0 | 0-10 | How much weight to give to each type of interaction. If you send in no weights, all weights will use the current dashboard defaults. If you send in at least one weight, all other weights will default to 0. Weights are multiplied by interaction counts: e.g. weightsComment at 1 and all others at 0 will find the most commented-on posts. weightLike at 1 and weightShare at 2 will give shares twice the impact as likes when computing scores.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [post objects](https://github.com/CrowdTangle/API/wiki/Post) and a [pagination object](https://github.com/CrowdTangle/API/wiki/Pagination) with URLs for both the next and previous page, if they exist. Below is an example response. 

<!-- https://api.crowdtangle.com/posts?token=TOKEN&listIds=235849&sortBy=custom -->
```
{
  "status": 200,
  "result": {
    "posts": [
      {
        "id": 1662400672,
        "platformId": "93625750491_10156590943270492",
        "platform": "Facebook",
        "date": "2016-02-09 15:00:00",
        "updated": "2016-03-01 02:04:41",
        "type": "photo",
        "message": "Happy Birthday to #Phillies Wall of Famer John Kruk!",
        "expandedLinks": [
          {
            "original": "https://www.facebook.com/Phillies/photos/a.188899285491.269976.93625750491/10156590943270492/?type=3",
            "expanded": "https://www.facebook.com/Phillies/photos/a.188899285491.269976.93625750491/10156590943270492/?type=3"
          }
        ],
        "link": "https://www.facebook.com/Phillies/photos/a.188899285491.269976.93625750491/10156590943270492/?type=3",
        "postUrl": "https://www.facebook.com/Phillies/posts/10156590943270492",
        "subscriberCount": 1684347,
        "score": 8.738522954091817,
        "media": [
          {
            "type": "photo",
            "url": "https://scontent.xx.fbcdn.net/hphotos-xfp1/v/t1.0-9/p720x720/12728987_10156590943270492_90073343638331316_n.jpg?oh=c7a16bfd8b41e13fdf54e62daa07795c&oe=576AD842",
            "height": 720,
            "width": 720,
            "full": "https://scontent.xx.fbcdn.net/hphotos-xfp1/v/t1.0-9/p720x720/12728987_10156590943270492_90073343638331316_n.jpg?oh=c7a16bfd8b41e13fdf54e62daa07795c&oe=576AD842"
          }
        ],
        "statistics": {
          "actual": {
            "likeCount": 11475,
            "shareCount": 1197,
            "commentCount": 465,
            "loveCount": 0,
            "wowCount": 0,
            "hahaCount": 0,
            "sadCount": 0,
            "angryCount": 0
          },
          "expected": {
            "likeCount": 1966,
            "shareCount": 160,
            "commentCount": 80,
            "loveCount": 0,
            "wowCount": 0,
            "hahaCount": 0,
            "sadCount": 0,
            "angryCount": 0
          }
        },
        "account": {
          "id": 992,
          "name": "Philadelphia Phillies",
          "handle": "Phillies",
          "profileImage": "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/17554304_10158560861625492_845952810880537491_n.jpg?oh=79c8c102377f9cf19fafada807fcece4&oe=594D229D",
          "subscriberCount": 1703396,
          "url": "https://www.facebook.com/93625750491",
          "platform": "Facebook",
          "platformId": "93625750491",
          "verified": true
        }
      },
      {
        "id": 1420254373,
        "platformId": "19614945368_10153444965190369",
        "platform": "Facebook",
        "date": "2016-01-10 18:00:00",
        "date": "2017-04-13 03:02:50",
        "type": "native_video",
        "message": "My cats are always coming up with new, innovative ways to sit around.",
        "expandedLinks": [
          {
            "original": "https://www.facebook.com/TaylorSwift/videos/10153444965190369/",
            "expanded": "https://www.facebook.com/TaylorSwift/videos/10153444965190369/"
          }
        ],
        "link": "https://www.facebook.com/TaylorSwift/videos/10153444965190369/",
        "postUrl": "https://www.facebook.com/TaylorSwift/posts/10153444966305369",
        "subscriberCount": 73987186,
        "score": 1.9512645914396887,
        "media": [
          {
            "type": "video",
            "url": "https://video.xx.fbcdn.net/hvideo-xpf1/v/t42.1790-2/12554346_488798491321974_655798697_n.mp4?efg=eyJybHIiOjY5MywicmxhIjo1MTIsInZlbmNvZGVfdGFnIjoic3ZlX3NkIn0%3D&rl=693&vabr=385&oh=c4b0d0a140392ed1e70467ad873dcfc2&oe=5695EC62",
            "height": 0,
            "width": 0
          },
          {
            "type": "photo",
            "url": "https://scontent.xx.fbcdn.net/hvthumb-xpf1/v/t15.0-10/12474268_154354148269681_1401415196_n.jpg?oh=b115918988612d0127afb88fc9aacfbe&oe=5707855C",
            "height": 640,
            "width": 640,
            "full": "https://scontent.xx.fbcdn.net/hvthumb-xpf1/v/t15.0-10/12474268_154354148269681_1401415196_n.jpg?oh=b115918988612d0127afb88fc9aacfbe&oe=5707855C"
          }
        ],
        "statistics": {
          "actual": {
            "likeCount": 311401,
            "shareCount": 29805,
            "commentCount": 13871,
            "loveCount": 2225,
            "wowCount": 50,
            "hahaCount": 1168,
            "sadCount": 4,
            "angryCount": 10
          },
          "expected": {
            "likeCount": 141778,
            "shareCount": 4693,
            "commentCount": 3434,
            "loveCount": 13820,
            "wowCount": 609,
            "hahaCount": 239,
            "sadCount": 24,
            "angryCount": 49
          }
        },
        "account": {
          "id": 9083,
          "name": "Taylor Swift",
          "handle": "TaylorSwift",
          "profileImage": "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/12998749_10153659625475369_5264917631114672817_n.jpg?oh=7675ec737f0b429cbf669b6584fe7ebe&oe=5985F4B9",
          "subscriberCount": 74585525,
          "url": "https://www.facebook.com/19614945368",
          "platform": "Facebook",
          "platformId": "19614945368",
          "verified": true
        }
      }
    ],
    "pagination": {
      "nextPage": "https://api.crowdtangle.com/posts?token=[your-token-here]&filterBy=overperforming&endDate=2016-02-13T00:41&startDate=2016-02-12T18:41:02&count=10&offset=10"
    }
  }
}
```

## GET /post/:id

Retrieves a specific post. There are two versions of this endpoint, depending upon what you need. Both return the same data. Please note that you must use a dashboard token that corresponds to the post platform - i.e. an Instagram token for Instagram posts, and a Facebook token for Facebook posts.

Please also note that the ID format for Facebook and Instagram are different. For Instagram, it's [post_id]_[page_id], while for Facebook, it's [page_id]_[post_id].

#### Endpoint - Platform ID

`GET http://api.crowdtangle.com/post/:id`

#### Parameters

Parameter | Description
----------|-------------
id | The ID of the post on its platform. This is provided as a path variable in the URL. For Facebook and Instagram, requires the full [number]_[number] ID format.
includeHistory | `null` (does not include) | `true` | Includes timestep data for growth of each post returned.
account | The slug or ID of the posting account on its platform. This is required for Reddit, ignored for Facebook and Instagram (where a post ID contain the account's ID).

#### Endpoint - CrowdTangle ID

`GET http://api.crowdtangle.com/ctpost/:id`

#### Parameters

Parameter | Description
----------|-------------
id | The CrowdTangle ID of the post. This is provided as a path variable in the URL.

#### Response

The response contains a status code and a result. The result is an array of posts containing a single [post](https://github.com/CrowdTangle/API/wiki/Post).

<!-- https://api.crowdtangle.com/posts/1686762829?token=TOKEN -->
```
{
  "status": 200,
  "result": {
    "posts": [
      {
        "id": 1686762829,
        "platformId": "47657117525_10154014482272526",
        "platform": "Facebook",
        "date": "2016-02-12 23:38:46",
        "date": "2016-03-04 07:14:58",
        "type": "native_video",
        "message": "Draymond at Foot Locker for #NBAAllStarTO",
        "expandedLinks": [
          {
            "original": "https://www.facebook.com/warriors/videos/10154014482272526/",
            "expanded": "https://www.facebook.com/warriors/videos/10154014482272526/"
          }
        ],
        "link": "https://www.facebook.com/warriors/videos/10154014482272526/",
        "postUrl": "https://www.facebook.com/warriors/posts/10154014482272526",
        "subscriberCount": 6041837,
        "score": 1.8692512774938903,
        "media": [
          {
            "type": "video",
            "url": "https://www.facebook.com/video/playback/playlist.m3u8?v=10154014482272526",
            "height": 0,
            "width": 0
          },
          {
            "type": "photo",
            "url": "https://scontent.xx.fbcdn.net/hprofile-xlp1/v/t1.0-1/fb20/p720x720/12509575_10153943497772526_1753828545744411762_n.png?oh=cf8823a466945bfbcc5afbbb9d923ce1&oe=5737366B",
            "height": 720,
            "width": 720,
            "full": "https://scontent.xx.fbcdn.net/hprofile-xlp1/v/t1.0-1/fb20/p720x720/12509575_10153943497772526_1753828545744411762_n.png?oh=cf8823a466945bfbcc5afbbb9d923ce1&oe=5737366B"
          }
        ],
        "statistics": {
          "actual": {
            "likeCount": 25357,
            "shareCount": 784,
            "commentCount": 5947,
            "loveCount": 0,
            "wowCount": 0,
            "hahaCount": 0,
            "sadCount": 0,
            "angryCount": 0
          },
          "expected": {
          "likeCount": 28802,
          "shareCount": 1740,
          "commentCount": 322,
          "loveCount": 0,
          "wowCount": 0,
          "hahaCount": 0,
          "sadCount": 0,
          "angryCount": 0
          }
        },
        "account": {
          "id": 19889,
          "name": "Golden State Warriors",
          "handle": "warriors",
          "profileImage": "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/15032047_10154817793667526_7857226257301986739_n.jpg?oh=6e9e8a158198356e0556ba86eff9978c&oe=5990AE08",
          "subscriberCount": 10646988,
          "url": "https://www.facebook.com/47657117525",
          "platform": "Facebook",
          "platformId": "47657117525",
          "verified": true
        }
      }
    ]
  }
}
``` 
