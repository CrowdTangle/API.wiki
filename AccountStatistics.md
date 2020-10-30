### AccountStatistics

An AccountStatistics object represents the aggregate statistics of an [account](https://github.com/CrowdTangle/API/wiki/Account) over the specified time. A list of these objects makes up a leaderboard, see examples in [/leaderboard](https://github.com/CrowdTangle/API/wiki/Leaderboard).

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
loveCount | int | Total number of loves.
postCount | int | Total number of posts posted for the given aggregation.
repostCount | int | Total number of reposts.
sadCount | int | Total number of sads.
shareCount | int | Total number of shares.
totalInteractionCount | int | The sum of the individual metric counts. E.g., likeCount + shareCount + commentCount.
upCount | int | Total number of upvotes.
wowCount | int | Total number of wows.
careCount | int | Total number of cares.
threePlusMinuteVideoCount | int | The view count for the aggregation's videos of length 3 minutes or longer.
videoTotalViewCount | int | The combined views for native Facebook videos of both the views from the parent posts and their shares
videoAllCrosspostsViewCount | int | The total number of views, across all crossposts, for Facebook native videos that have been cross-posted on Facebook. 
videoPostViewCount | int | On Facebook, the number of views accumulated directly from the aggregation's posts. This does not include video views accumulated from shares of that post.
totalVideoTimeMS | int | Total video time in milliseconds.

### <a name="SubscriberData"></a>SubscriberData

The subscriberData for the given date range.

Property | Type | Description
---------|------|--------------
finalCount | int | The number of the subscribers the account had at the end of the date range. 
initialCount | int | The number of subscribers the account had at the start of the date range.
notes | String | Human-readable notes. Counts may not be available for selected date ranges based on when we started tracking an account within CrowdTangle.  If initialCount or finalCount is 0, we likely were not tracking the account at that time. This can be confirmed by referencing the notes section which could look like this: "No subscriberCount available for beginning of time range."  If the note section is present at all, any calculations made with subscriberCount data will need to take into account potentially missing data.