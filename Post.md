### Post
A post object represents a single post from any of the supported platforms (e.g., Facebook, Instagram). All posts also contain an [account object](https://github.com/CrowdTangle/API/wiki/Account). Below are the properties of a post. See examples in [/posts](https://github.com/CrowdTangle/API/wiki/Posts).

#### Properties

Property | Type | Description 
---------|------|-------------
account | [Account](https://github.com/CrowdTangle/API/wiki/Account) | See [account](https://github.com/CrowdTangle/API/wiki/Account).
brandedContentSponsor | [Account](https://github.com/CrowdTangle/API/wiki/Account) | See [account](https://github.com/CrowdTangle/API/wiki/Account).  This field is only present for Facebook Page posts where there is a sponsoring Page.
caption | text | The caption to a photo, if available.
date | date ("yyyy&#8209;mm&#8209;dd&nbsp;hh:mm:ss") | The date and time the post was published. Time zone is UTC.
description | text | Further details, if available. Associated with links or images across different platforms.
expandedLinks | map of text | A map where the keys are the original links that came in the post (which are often shortened), and the values are the expanded links. 
id | int | The unique identifier of the post in the CrowdTangle system. This ID is specific to CrowdTangle, not the platform from which the post originated.
imageText | string | The text, if it exists, within an image.
link | string | An external URL that the post links to, if available. (Facebook only)
media | array of [media](#media) | An array of available media for the post.
message | text | The user-submitted text on a post.
platform | enum (facebook, instagram, reddit) | The platform on which the post was posted. E.g., Facebook, Instagram, etc.
platformId | string | The platform's ID for the post.
postUrl | string | The URL to access the post on its platform.
score | double | The score of a post as measured by the request. E.g. it will represent the overperforming score if the request `sortBy` specifies `overperforming`, the interaction rate if the request specifies `interaction_rate`, etc.
statistics | [Statistics](#statistics) | Performance metrics associated with the post. 
subscriberCount | int | The number of subscriber the account had *when the post was published*. This is in contrast to the subscriberCount found on the [account](https://github.com/CrowdTangle/API/wiki/Account), which represents the current number of subscribers an account has.
type | enum (album, episode, extra_clip, igtv, link, live_video, live_video_complete, live_video_scheduled, native_video, photo, status, trailer, video, vine, youtube) | The type of the post.
updated | date ("yyyy&#8209;mm&#8209;dd&nbsp;hh:mm:ss") | The date and time the post was most recently updated in CrowdTangle, which is most often via getting new scores from the platform. Time zone is UTC.
videoLengthMS | int | The length of the video in milliseconds.
liveVideoStatus | string ("live", "completed", "upcoming") | The status of the live video.
newId | string ("account.id\|postExternalId") |  A new variable that contains the soon-to-be ID of the post. See [API Changes - Post IDs](https://help.crowdtangle.com/en/articles/4450296-api-changes-post-ids)

### <a name="statistics"></a>Statistics
Two sets of metrics for a post: `actual` and `expected`. `actual` represents the actual metrics of the post, e.g., likeCount or commentCount. `expected` represents what that post's metrics were expected to be given that post's properties, as calculated by CrowdTangle. These metrics differ by `platform`. For instance, Facebook will include, "likeCount," "commentCount," and "shareCount" while Instagram includes "favoriteCount" and "commentCount." The full list is below. 

#### Properties

Property | Type | Description
---------|------|-------------
actual | Map&lt;String,&nbsp;Long&gt; | A set of key-value pairs representing the actual metrics of the post.
expected | Map&lt;String,&nbsp;Long&gt; | A set of key-values pairs representing the metrics CrowdTangle expected a post like this to accrue.

##### Possible Metrics

Property | platforms
---------|-------------
angryCount | Facebook
commentCount | Facebook, Instagram, Reddit 
favoriteCount | Instagram
hahaCount | Facebook
likeCount | Facebook
loveCount | Facebook
sadCount | Facebook
shareCount | Facebook
upCount | Reddit
wowCount | Facebook
thankfulCount* | Facebook
careCount | Facebook

*The purple flower "Thankful" reaction was a temporary reaction available in 2016 and 2017. (See more [HERE](https://about.fb.com/news/2017/05/join-facebook-in-celebrating-moms-around-the-world/)). This metric surfaces thankfulCount for legacy posts that accrued Thankful reactions prior to the reaction's removal from Facebook.


### <a name="media"></a>Media
The media object represents a piece of media (e.g., video, photo) for a post. It contains the type, source and any additional metadata.

#### Properties

Property | Type | Description
---------|------|-------------
full | string | The source of the full-sized version of the media. 
height | int | The height of the media.
type | enum (photo or video) | The type of the media.
url | string | The source of the media.
width | int | The width of the media.
