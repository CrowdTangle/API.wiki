### Getting Started

Welcome to the CrowdTangle API! You can use the CrowdTangle API to access posts, the leaderboard and the link-checker. The CrowdTangle API is currently in a private-beta. Please contact your CrowdTangle representative for access. If you have access to the API, you can locate your API key via your dashboard under settings > API Access.

#### Authentication 

The CrowdTangle API expects the API key to be included either as a custom header with the name `x-api-key` or as a `token` query parameter.

E.g.,
```
// as a custom header
x-api-key: your-api-key

// as a query parameter 
api.crowdtangle.com/posts?token=your-api-key
```
