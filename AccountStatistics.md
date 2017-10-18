### AccountStatistics

An AccountStatistics object represents the aggregate statistics of an [account](https://github.com/CrowdTangle/API/wiki/Account) over the specified time. A list of these objects makes up a leaderboard, see examples in [/leaderboard](https://github.com/CrowdTangle/API/wiki/Leaderboard).

*NOTE: Twitter's [Developer Policy](https://developer.twitter.com/en/developer-terms/agreement-and-policy#f-be-a-good-partner-to-twitter) mandates that we transmit nothing via the API but Tweet IDs or User IDs, so any Twitter fields that do not meet that policy will be blank or removed. To reconstruct tweets or users, you must make API calls to Twitter with the data you get back.*

#### Properties

Property | Type | Description 
---------|------|-------------
account | [account](https://github.com/CrowdTangle/API/wiki/Account) | Details about the account not related to statistics.
breakdown | Map&lt;String, [StatisticSet](https://github.com/CrowdTangle/API/wiki/AccountStatistics#StatisticSet)&gt; | A StatisticSet for each type of [post](https://github.com/CrowdTangle/API/wiki/Post) the account posted. E.g. photo, video, etc.
subscriberData | [SubscriberData](https://github.com/CrowdTangle/API/wiki/AccountStatistics#SubscriberData) | The subscriberCounts relevant to the date range requested.
summary | [StatisticSet](https://github.com/CrowdTangle/API/wiki/AccountStatistics#StatisticSet) | An aggregate StatisticSet of the `breakdown`.

### <a name="StatisticSet"></a>StatisticSet

Aggregate data for the account in question. Includes basic metrics (likeCount, commentCount, shareCount) as well as some additional metrics. Some of these metrics are platform specific. See [Post/statistics](https://github.com/CrowdTangle/API/wiki/Post#statistics) for the by-platform breakdown.

Property | Type | Description
---------|------|--------------
angryCount | int | Total number of angrys.
commentCount | int | Total number of comments.
favoriteCount | int | Total number of favorites.
hahaCount | int | Total number of hahas.
interactionRate | double | The interactionRate for the given aggregation. This is provided at a percentage. E.g., An `interactionRate` of 1.324 is 1.32%, not 132%.
likeCount| int | Total number of likes for given aggregation.
loopCount | int | Total number of loops.
loveCount | int | Total number of loves.
postCount | int | Total number of posts posted for the given aggregation.
repostCount | int | Total number of reposts.
retweetCount | int | Total number of retweets.
sadCount | int | Total number of sads.
shareCount | int | Total number of shares.
totalInteractionCount | int | The sum of the individual metric counts. E.g., likeCount + shareCount + commentCount.
upCount | int | Total number of upvotes.
viewCount | int | Total number of views.
wowCount | int | Total number of wows.

### <a name="SubscriberData"></a>SubscriberData

The subscriberData for the given date range.

Property | Type | Description
---------|------|--------------
finalCount | int | The number of the subscribers the account had at the end of the date range. 
initialCount | int | The number of subscribers the account had at the start of the date range.
notes | String | Human-readable notes. Counts may not be available for selected date ranges based on when we started tracking an account within CrowdTangle.  If initialCount or finalCount is 0, we likely were not tracking the account at that time. This can be confirmed by referencing the notes section which could look like this: "No subscriberCount available for beginning of time range."  If the note section is present at all, any calculations made with subscriberCount data will need to take into account potentially missing data.