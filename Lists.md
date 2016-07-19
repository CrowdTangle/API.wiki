## GET /lists

Retrieve the lists, saved searches and saved post lists of the dashboard associated with the token sent in. 

#### Endpoint 

`GET http://api.crowdtangle.com/lists`

#### Parameters

This endpoint accepts no parameters other than the token. 

#### Response

```
{
status: 200,
result: {
lists: [
{
id: 68086,
title: "Celebrity Sightings",
type: "SAVED_POSTS"
},
{
id: 73914,
title: "test",
type: "SAVED_SEARCH"
},
{
id: 74344,
title: "Native Video",
type: "LIST"
}]
}
}```