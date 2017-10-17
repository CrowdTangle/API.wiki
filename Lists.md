## GET /lists

Retrieve the lists, saved searches and saved post lists of the dashboard associated with the token sent in. 

#### Endpoint 

`GET https://api.crowdtangle.com/lists`

#### Parameters

This endpoint accepts no parameters other than the token. 

#### Response

The Response contains both a status code and a result. The status will always be 200 if there is no error. The result contains an array of list objects. 

*Note: Twitter responses will return differently. See [Account documentation](https://github.com/CrowdTangle/API/wiki/Account) for details.*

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