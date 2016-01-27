### Post
A post object represents a single post from any of the supported platforms (e.g., Facebook, Twitter). All posts also contain an [account object](https://github.com/CrowdTangle/API/wiki/Account). Below are the properties of a post.

Property | Type | Description 
---------|------|-------------
id | int | the unique identifier of the post in the CrowdTangle system. This id is specific to CrowdTangle, not the platform from which the post originated.
platform | enum (facebook, twitter, reddit, vine, youtube, instagram) | the platform on which the post was posted. E.g., Facebook, Twitter, Reddit, etc.
date | date ("yyyy&#8209;mm&#8209;dd&nbsp;H:i:s") | The date and time the post was published.
caption | text | The caption to a photo, if available.
message | text | The user submitted text on a post.
postUrl | string | The url to access the post.
subscriberCount | int | The number of subscriber the account had *when the post was published*. This is in contrast to the subscriberCount found on the [account](https://github.com/CrowdTangle/API/wiki/Account), which represents the current number of subscribers an account has.
score | double | The score of a post as measured by the request. I.e. it will represent the overperforming score if the request `filterBy` specifies `overperforming`, the interaction rate if the request specifies `interaction_rate`, etc.
media | Array of [media](#media) | An array of available media for the post.
statistics | Array of [statistics](#statistics) | An array of performance metrics associated with the post. 
account | [Account](https://github.com/CrowdTangle/API/wiki/Account) | see [account](https://github.com/CrowdTangle/API/wiki/Account).

### <a name="statistics"></a> Statistics
Metrics for a post. These differ by `platform`. For instance, Facebook will include, "likeCount," "commentCount," and "shareCount" while twitter includes, "likeCount" and "retweetCount." The full list is below. 

Property | Type | Description
---------|------|-------------
name     | string | The name of the metric. E.g., likeCount, commentCount, shareCount.
value | number | The value of the metric. 

Full metric list by platform:

Platform | Metrics
---------|------
Facebook | `likeCount`, `commentCount`, `shareCount`
Twitter | `favoriteCount`, `retweetCount`
Instagram | `favoriteCount`, `commentCount`
Vine | `likeCount`, `commentCount`, `loopCount`, `repostCount`
Reddit | `upCount`, `commentCount`
Youtube | `viewCount`, `likeCount`, `commentCount`

### <a name="media"></a> Media
The media object represents a piece of media (e.g., video, photo) for a post. It contains the type, source and any additional metadata.

Property | Type | Description
---------|------|-------------
Type     | enum (photo or video) | The type of the media.
url | string | the source of the media.
Height | int | The height.
Width | int | The width.
full | string | The source of the full-sized version of the media. 
