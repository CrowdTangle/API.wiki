A post object represents a single post from any of the supported platforms (e.g., Facebook, Twitter). All posts also contain an [account object](https://github.com/CrowdTangle/API/wiki/Account). Below are the properties of a post.

Property | Type | Description | Example
---------|------|-------------|--------
id | int | the unique identifier of the post in the CrowdTangle system. This id is specific to CrowdTangle, not the platform from which the post originated. | 123456789
platform | string | the platform on which the post was posted. E.g., Facebook, Twitter, Reddit, etc. | "Facebook"
date | date ("yyyy&#8209;mm&#8209;dd&nbsp;H:i:s") | The date and time the post was published. | "1988-10-21 11:59:00"
caption | text | The caption to a photo, if available. | "A goliath grouper eating a shark."
message | text | The user submitted text on a post. | "Holy cow... I mean... fish." 
postUrl | string | The url to access the post. | "https://www.facebook.com/willyfoo/videos/10152802246519245/"
subscriberCount | int | The number of subscriber the account had *when the post was published*. This is in contrast to the subscriberCount found on the [account](https://github.com/CrowdTangle/API/wiki/Account), which represents the current number of subscribers an account has. | 22
score | double | The score of a post as measured by the request. I.e. it will represent the overperforming score if the request `filterBy` specifies `overperforming`, the interaction rate if the request specifies `interaction_rate`, etc. | 2.32243217
media | Array | An array of available media. The media object contains a type (photo, video) and a URL. Additionally, it will contain any metadata (if available) including height, width, full (the full size photo or video). | ```[{ "type": "video", "url":"https://video.xx.fbcdn.net/hvideo-xtp1/v/t42.1790-2/12639682_942316209186962_784602810_n.mp4?efg=eyJybHIiOjQzNSwicmxhIjo1MTIsInZlbmNvZGVfdGFnIjoic3ZlX3NkIn0%3D&rl=435&vabr=242&oh=cf7e90b1e7102460113f0738d795a00c&oe=56AA8D17" }]```
statistics | array | An array of performance metrics associated with the post. Each metric will contain a `name` property and a `value` property. These metrics differ by `platform`. For instance, Facebook will include, "likes," "comments," and "shares" while twitter includes, "likes" and "retweets." | ```[{"name":"likes", "value":3, "name": "comments", "value":2332, "name": "shares", "value": 746 }]```
account | object | see [account](https://github.com/CrowdTangle/API/wiki/Account). | see account.