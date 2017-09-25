## GET /lists/:listId/accounts

Retrieve the accounts for a given list.

#### Endpoint 

`GET https://api.crowdtangle.com/lists/:listId/accounts`

#### Parameters

This endpoint has

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of account objects. 

```
{
    status: 200,
    result: {
        lists: [{
            id: 1,
            title: "Best Star Wars Tweets",
            type: "SAVED_POSTS"
        },
        {
            id: 73914,
            title: "#r2d2",
            type: "SAVED_SEARCH"
        },
        {
            id: 74344,
            title: "Star Wars Characters",
            type: "LIST"
        }]
    }
}
```