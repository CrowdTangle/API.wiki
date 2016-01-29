### Errors

Every error returned by the CrowdTangle API will assume a standard format. The API will additionally return a proper http status as well. If a `200 ok` is returned, there was no error. 

#### Error Response

Property | Type | Description
---------|------|-------------
status | int | The HTTP status code.
code | int | The CrowdTangle error code. See [CrowdTangle Error Codes](https://github.com/CrowdTangle/API/wiki/Errors##errorcodes).
message | string | A user message describing the error.
url | string | A url for more information, if available. 

For example:

```
{
  "status": 401,
  "code": 30,
  "message": "Please supply an api token"
}
```
#### <a name="errorcodes"></a>CrowdTangle Error Codes

Code | Description
-----|------------
20 | Unknown Parameter
21 | Illegal Parameter Value
22 | Missing Parameter
30 | Missing Token
31 | Invalid Token
40 | Does Not Exist
41 | Not Allowed
