## GET /lists/:listId/accounts

Retrieve the accounts for a given list. Accounts may only be retrieved for [lists](https://github.com/CrowdTangle/API/wiki/List) of type `LIST`, as saved searches and saved posts do not have associated accounts.

#### Endpoint 

`GET https://api.crowdtangle.com/lists/:listId/accounts`


#### Parameters

Parameter | Default | Options | Description 
----------|---------|---------|-------------
count | `10` | `1-100` | The number of accounts to return.
offset | `0` | `>= 0` | The number of accounts to offset (generally used for pagination). Pagination links will also be provided in the response.
listId | `null` | N/A | The id of the list for which to retrieve accounts. This is provided as a path variable in the URL.

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of [account](https://github.com/CrowdTangle/API/wiki/Account) objects as well as pagination.

```
{
  status: 200,
  result: {
    accounts: [
      {
        id: 16959,
        name: "azcentral",
        handle: "azcentral",
        profileImage: "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/19990472_10155018361089032_2945071381880646962_n.png?oh=a36f620652de53eeaac186c53af85d6d&oe=5A3C774E",
        subscriberCount: 403090,
        url: "https://www.facebook.com/50978409031",
        platform: "Facebook",
        platformId: "50978409031",
        verified: true
      },
      {
        id: 6167,
        name: "Boston Herald",
        handle: "bostonherald",
        profileImage: "https://scontent.xx.fbcdn.net/v/t1.0-1/p50x50/21731208_10155831538086600_2225082974562916599_n.jpg?oh=ed682b24d135fa249af6d1368de47cfe&oe=5A535455",
        subscriberCount: 150510,
        url: "https://www.facebook.com/197211981599",
        platform: "Facebook",
        platformId: "197211981599",
        verified: true
      },
    ],
    pagination: {
      nextPage: "https://api.crowdtangle.com/lists/<the listId>/accounts?token=<token>&count=10&offset=10"
    }
  }
}
```