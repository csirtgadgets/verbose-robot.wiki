# Getting Started
## Authorization

There's a bug in the Swagger doc (see below) that doesn't represent the Authorization header required to make a request. MAKE SURE YOU SET THIS HEADER.
```bash
$ curl -H "Authorization:1234" -XGET http://localhost:5000/ping/
{"status":"success","data":1556461513.2444939613}
```

## OpenAPI (AKA: Swagger)
The REST API doc is now available via your local CIF instance using [Swagger](https://swagger.io/). Simply navigate to http://localhost:5000 using your browser to begin.

![](https://user-images.githubusercontent.com/474878/41933210-388c8998-7951-11e8-8f4b-c27dd3857ffe.png)
