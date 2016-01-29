### Account

An Account Object represents a page, account or user on a given platform.

#### Properties

Property | Type | Descriptions
---------|------|-------------
id | int | the unique identifier of the account in the CrowdTangle system. This id is specific to CrowdTangle, not the platform on which the account exists. 
name | string | the name of the account.
handle | string | the handle or vanity url of the account.
profileImage | string | A url pointing at the profile image.
subscriberCount | int | The number of subscribers/likes/followers the account has.
url | string | A link to the account on the respective platform.
verified | boolean | Whether or not the account is verified by the platform.
platform | enum (facebook, twitter, reddit, vine, youtube, instagram) | The platform on which the account exists. 