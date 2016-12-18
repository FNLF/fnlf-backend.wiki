### Eve response
All responses without 500 will be of the format:
```
{"_status": "ERR", "_error": {"message": "No HI for club 300-F", "code": 400}}
```
`_status` will give an `ERR | OK?`, then the `_error` field will expand on that.

The server will send the http status code in it's response headers.

### 4xx Client errors
#### 400 Bad Request
When the server cannot process the request due to a misconfiguration from the client, ie no HI for a given club.

### 5xx Server errors
#### 503 Service Unavailable
If the web server cannot find any instances of the api or the mongodb connection is missing.