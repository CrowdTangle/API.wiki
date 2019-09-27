### List

A List Object represents a list, saved search or saved post list in a dashboard [/lists](https://github.com/CrowdTangle/API/wiki/Lists).

#### Properties

Property | Type | Descriptions
---------|------|-------------
title | string | The title of the list as it appears in the dashboard
id | int | The unique identifier of the list in the CrowdTangle system. Use this id when querying by the `listIds` parameters.
type | enum (SAVED_SEARCH, SAVED_POSTS, LIST) | The type of the list corresponding with its function in the dashboard. 