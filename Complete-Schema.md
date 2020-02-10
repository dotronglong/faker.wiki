Below is complete schema for faker

```json
{
  "plugins": {
    "delay": 500,
    "cors": true
  },
  "request": {
    "scheme": "http",
    "host": "localhost",
    "port": 3030,
    "method": "get",
    "path": "/some-urls",
    "headers": {
      "content-type": "application/json"
    }
  },
  "response": {
    "statusCode": 200,
    "headers": {
      "content-type": "application/json; charset=utf-8",
      "trace-id": "some-trace-id"
    },
    "body": [
      {
        "id": 1,
        "name": "John"
      },
      {
        "id": 2,
        "name": "Marry"
      }
    ]
  }
}
```

### Properties

* `plugins`:
  * `delay`: (*optional*) delays response for a number of milliseconds (good to test behaviours in slow connection)
  * `cors`: (*optional*) add CORS response's headers
* `request`: configures request's specification
  * `scheme`: (*optional*) matches request's url scheme, such as `https`, `http`, `ftp`
  * `host`: (*optional*) matches the host of url
  * `port`: (*optional*) an integer represents for port of request
  * `path`: request's path, includes request's query
  * `method`: request's method, e.g, `GET`, `POST`, this field is *case-insensitive*
  * `headers`: (*optional*) request must contain all of headers specified
* `response`: configure response to be returned
  * `code`: (*optional*) response's code, for example, *200*, *500*
  * `headers`: (*optional*) response's headers
  * `body`: response's body

Last but not least, if `faker` could not find appropriate schema, a `404` response will be returned.