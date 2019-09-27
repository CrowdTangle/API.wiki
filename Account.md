### Account

An Account Object represents a page, account or user on a given platform. See examples in [/posts](https://github.com/CrowdTangle/API/wiki/Posts).

#### Properties

Property | Type | Descriptions
---------|------|-------------
handle | string | The handle or vanity URL of the account.
id | int | The unique identifier of the account in the CrowdTangle system. This ID is specific to CrowdTangle, not the platform on which the account exists. 
name | string | The name of the account.
platform | enum (facebook, instagram, reddit) | The platform on which the account exists.
platformId | string | The platform's ID for the account. This is not shown for Facebook public users.
profileImage | string | A URL pointing at the profile image.
subscriberCount | int | The number of subscribers/likes/followers the account has.
url | string | A link to the account on its platform.
verified | boolean | Whether or not the account is verified by the platform, if supported by the platform. If not supported, will return false.