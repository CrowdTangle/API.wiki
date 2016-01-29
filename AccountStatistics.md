### AccountStatistics

An AccountStatistics object represents aggregate statistics of an [account](https://github.com/CrowdTangle/API/wiki/Account) over the specified time. Together, a list these object makes up a leaderboard.

#### Properties

Property | Type | Description 
---------|------|-------------
account | [account](https://github.com/CrowdTangle/API/wiki/Account) | The account with which the statistics are concerned.
summary | [StatisticSet](https://github.com/CrowdTangle/API/wiki/AccountStatistics#StatisticSet) | A aggregate StatisticSet of the `breakdown`.
breakdown | Map&lt;String, [StatisticSet](https://github.com/CrowdTangle/API/wiki/AccountStatistics#StatisticSet)&gt; | a StatisticSet for each type of [post](https://github.com/CrowdTangle/API/wiki/Post) the account posted. 
subscribersData | [SubscriberData](https://github.com/CrowdTangle/API/wiki/AccountStatistics#SubscriberData) | The subscriberCounts relevant to the date range requested.

### <a name="StatisticSet"></a>StatisticSet

Aggregate data for the account in question. Includes basic metrics (likeCount, commentCount, shareCount) as well as some additional metrics. Some of these metrics are platform specific. See [Post#statistics](https://github.com/CrowdTangle/API/wiki/Post#statistics) for the by-platform breakdown.

Property | Type | Description
---------|------|--------------
likeCount| int | Total number of likes for given aggregation.
commentCount | int | Total number of comments.
shareCount | int | Total number of shares.
upCount | int | Total number of ups.
viewCount | int | Total number of views.
loopCount | int | Total number of loops.
favoriteCount | int | Total number of favorites.
repostCount | int | Total number of reposts.
retweetCount | int | Total number of retweets.
totalInteractionCount | int | The sum of the individual metric counts. E.g., likeCount + shareCount + commentCount.
postCount | int | Total number of posts posted for the given aggregation.
interactionRate | double | The interactionRate for the given aggregation. 

### <a name="SubscriberData"></a>SubscriberData

The subscriberData for the given date range.

Property | Type | Description
---------|------|--------------
initialCount | int | The number of subscribers the account had at the start of the date range.
finalCount | int | The number of the subscribers the account has at the end of the date range. 