### Important Update to the CrowdTangle API
CrowdTangle will no longer be available after August 14, 2024. [Learn More](https://help.crowdtangle.com/en/articles/9014544).

The responses from all API endpoints will include a new field `deprecation_notice` and an additional HTTP Header `X-CrowdTangle-Deprecation-Notice`. 

### Getting Started

Welcome to the CrowdTangle API! You can use the CrowdTangle API to access posts, the leaderboard and the link-checker. Please contact your CrowdTangle representative for access. If you have access to the API, you can locate your API token via your dashboard under Settings > API Access. 

#### Authentication 

The CrowdTangle API expects the API token to be included either as a custom header with the name `x-api-token` or as a `token` query parameter.

```
// as a custom header
curl "https://api.crowdtangle.com/posts"
  -H "x-api-token: your-api-token"

// as a query parameter 
curl "https://api.crowdtangle.com/posts?token=your-api-token"
```

#### Making a Request

All requests to the CrowdTangle API are made via GET to `https://api.crowdtangle.com/`. You must use https. Please visit the [API Cheat Sheet](https://help.crowdtangle.com/en/articles/3443476-api-cheat-sheet) to understand how pagination works with our API.

Below are the available endpoints:

##### [GET /posts](https://github.com/CrowdTangle/API/wiki/Posts)
##### [GET /post](https://github.com/CrowdTangle/API/wiki/Posts#get-postid)
##### [GET /posts/search](https://github.com/CrowdTangle/API/wiki/Search)
##### [GET /leaderboard](https://github.com/CrowdTangle/API/wiki/Leaderboard)
##### [GET /links](https://github.com/CrowdTangle/API/wiki/Links)
##### [GET /lists](https://github.com/CrowdTangle/API/wiki/Lists)

##### Postman Template
[Postman](https://www.getpostman.com/) is a free API management software. [Click here to download a JSON file that you can import into Postman (unzip the file to access)](https://www.crowdtangle.com/assets/API-Demo.postman_collection.json.zip), and get a template for each endpoint. Please note that all parameters may not be present in the template; please view the Github API documentation to explore all parameter options. 

 
Happy coding!
 