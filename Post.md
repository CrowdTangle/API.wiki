### Post
A post object represents a single post from any of the supported platforms (e.g., Facebook, Twitter). All posts also contain an [account object](https://github.com/CrowdTangle/API/wiki/Account). Below are the properties of a post.

Property | Type | Description 
---------|------|-------------
id | int | the unique identifier of the post in the CrowdTangle system. This id is specific to CrowdTangle, not the platform from which the post originated.
platform | string | the platform on which the post was posted. E.g., Facebook, Twitter, Reddit, etc.
date | date ("yyyy&#8209;mm&#8209;dd&nbsp;H:i:s") | The date and time the post was published.
caption | text | The caption to a photo, if available.
message | text | The user submitted text on a post.
postUrl | string | The url to access the post.
subscriberCount | int | The number of subscriber the account had *when the post was published*. This is in contrast to the subscriberCount found on the [account](https://github.com/CrowdTangle/API/wiki/Account), which represents the current number of subscribers an account has.
score | double | The score of a post as measured by the request. I.e. it will represent the overperforming score if the request `filterBy` specifies `overperforming`, the interaction rate if the request specifies `interaction_rate`, etc.
media | Array of [media](#media) | An array of available media. The media object contains a type (photo, video) and a URL. Additionally, it will contain any metadata (if available) including height, width, full (the full size photo or video).
statistics | Array of [statistics](#statistics) | An array of performance metrics associated with the post. Each metric will contain a `name` property and a `value` property. These metrics differ by `platform`. For instance, Facebook will include, "likes," "comments," and "shares" while twitter includes, "likes" and "retweets."
account | object | see [account](https://github.com/CrowdTangle/API/wiki/Account).

### <a name="statistics"></a> Statistics

### <a name="media"></a> Media