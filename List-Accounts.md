## GET /lists/:listId/accounts

Retrieve the accounts for a given list. Accounts may only be retrieved for [lists](https://github.com/CrowdTangle/API/wiki/List) of type `LIST`, as saved searches and saved posts do not have associated accounts. 

#### Endpoint 

`GET https://api.crowdtangle.com/lists/:listId/accounts` (note that :listID is a placeholder for the actual List ID)

#### Path Variables

Path Variable | Default | Options | Description 
----------|---------|---------|-------------
:listId | `null` | N/A | The id of the list for which to retrieve accounts. This is provided as a path variable in the URL.

#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
count | `10` | `1-100` | The number of accounts to return.
offset | `0` | `>= 0` | The number of accounts to offset (generally used for pagination). Pagination links will also be provided in the response.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [account](https://github.com/CrowdTangle/API/wiki/Account) objects as well as pagination.

```
{
  status: 200,
  result: {
    accounts: accounts: [
      {
        id: 33489,
        name: "Boy Meets World",
        handle: "BoyMeetsWorldSeries",
        profileImage: "https://scontent.xx.fbcdn.net/v/t1.0-1/c5.0.50.50/p50x50/1382900_600828769956575_572621860_n.jpg?_nc_log=1&oh=110860b6102d0f329bc50a0ff5e7f647&oe=5A43F78B",
        subscriberCount: 1849815,
        url: "https://www.facebook.com/140454185994038",
        platform: "Facebook",
        platformId: "140454185994038",
        verified: true
      },
      {
        id: 22058,
        name: "Degrassi",
        handle: "Degrassi",
        profileImage: "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/12278779_1084385964905430_1298363000250091030_n.png?_nc_log=1&oh=5fcac90a23e56dee74f1b4c9c462a388&oe=5A3C061D",
        subscriberCount: 258225,
        url: "https://www.facebook.com/406329686044398",
        platform: "Facebook",
        platformId: "406329686044398",
        verified: true
      },
      {
        id: 29627,
        name: "The Fresh Prince of Bel-Air",
        handle: "TheFreshPrinceofBelAir",
        profileImage: "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/1896836_815560961813845_1971629711310834678_n.jpg?_nc_log=1&oh=d3152897a758459d406c55abb5b2c283&oe=5A847EB8",
        subscriberCount: 11543119,
        url: "https://www.facebook.com/125439947492620",
        platform: "Facebook",
        platformId: "125439947492620",
        verified: true
      }
    ],
    pagination: {
      nextPage: "https://api.crowdtangle.com/lists/<the listId>/accounts?token=<token>&count=10&offset=10"
    }
  }
}
```