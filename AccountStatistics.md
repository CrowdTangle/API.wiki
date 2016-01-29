### AccountStatistics

An AccountStatistics object represents aggregate statistics of an [account](https://github.com/CrowdTangle/API/wiki/Account) over the specified time. Together, a list these object makes up a leaderboard.

#### Properties

Property | Type | Description 
---------|------|-------------
account | [account](https://github.com/CrowdTangle/API/wiki/Account) | The account with which the statistics are concerned.
summary | [StatisticSet](https://github.com/CrowdTangle/API/wiki/AccountStatistcs#StatisticSet) | A aggregate StatisticSet of the `breakdown`.
breakdown | Map&lt;String, [StatisticSet](https://github.com/CrowdTangle/API/wiki/AccountStatistcs#StatisticSet)&gt; | a StatisticSet for each type of [post](https://github.com/CrowdTangle/API/wiki/Post) the account posted. 
subscribersData | [SubscriberData](https://github.com/CrowdTangle/API/wiki/AccountStatistcs#SubscriberData) | The subscriberCounts relevant to the date range requested.