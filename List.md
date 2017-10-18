### List

A List Object represents a list, saved search or saved post list in a dashboard [/lists](https://github.com/CrowdTangle/API/wiki/Lists).

*NOTE: Twitter's [Developer Policy](https://developer.twitter.com/en/developer-terms/agreement-and-policy#f-be-a-good-partner-to-twitter) mandates that we transmit nothing via the API but Tweet IDs or User IDs, so any Twitter fields that do not meet that policy will be blank or removed. To reconstruct tweets or users, you must make API calls to Twitter with the data you get back.*

#### Properties

Property | Type | Descriptions
---------|------|-------------
title | string | The title of the list as it appears in the dashboard
id | int | The unique identifier of the list in the CrowdTangle system. Use this id when querying by the `listIds` parameters.
type | enum (SAVED_SEARCH, SAVED_POSTS, LIST) | The type of the list corresponding with its function in the dashboard. 