## Delay

Allow to delay in sending response to client (in milliseconds)

```json
{
  "plugins": [
    {
      "name": "delay",
      "args": { "duration": 500 }
    }
  ]
}
```

## Random

Random is a plugin to generate random data

```json5
{
  "plugins": [
    {"name": "random"}
  ],
  "request": { /* */ },
  "response": {
    "body": [
      {
        "id": "#random:int:min=1000&max=9999#",
        "name": "#random:word:count=5#",
        "age": "#random:int:min=10&max=100#",
        "email": "#random:email#",
        "is_enabled": "#random:bool#"
      },
      {
        "id": "#random:int:min=1000&max=9999#",
        "name": "#random:name:female=true#",
        "age": "#random:int:min=10&max=100#",
        "email": "#random:email#",
        "uuid": "#random:uuid#"
      }
    ]
  }
}
```

## Timestamp

This is a plugin to reflect current timestamp

```json5
{
  "plugins": [
    {
      "name": "timestamp",
      "args": { "in": "milliseconds" }
    }
  ],
  "request": { /* */ },
  "response": {
    "body": [
      {
        "id": 1
        "name": "John Doe",
        "created_at": "#timestamp#",
        "updated_at": "#timestamp#"
      }
    ]
  }
}
```

## List

This is a plugin to create a list of items. This plugin can be used with other plugins (e.g, random, timestamp) as long as it is placed above other plugins

#### List as Body
```json
{
  "plugins": [
    {
      "name": "list",
      "args": {
        "count": 5,
        "item": {
          "name": "John",
          "age": 35
        }
      }
    }
  ],
  "request": {
    "method": "GET",
    "path": "/list?body"
  },
  "response": {
    "body": []
  }
}
```

#### List as Field
```json
{
  "plugins": [
    {
      "name": "list",
      "args": {
        "count": 5,
        "item": {
          "name": "John",
          "age": 35
        },
        "field": "data"
      }
    }
  ],
  "request": {
    "method": "GET",
    "path": "/list?field"
  },
  "response": {
    "body": {
      "data": [],
      "pagination": {
        "page": 1,
        "count": 10,
        "size": 5
      }
    }
  }
}
```

## Command

This plugin allows to run external script and direct output to a field in response. For example, we can create a node.js script simply generates api signature and put the result in response's header

**Arguments**

- `cmd`: an array as command string
- `dir`: working directory
- `prop`: body's properties or header key
- `section`: target section (`header` or `body`)
- `timeout`: define maximum execution time for command (in milliseconds)
- `cache`: cache the result, it prevents faker from running command in certain time, so as to improve speed
- `ttl`: cache's time-to-live (in milliseconds)

```json
{
  "plugins": [
    {
      "name": "command",
      "args": {
        "cmd": ["java", "Sample"],
        "dir": "./mocks",
        "prop": "api-key",
        "section": "header",
        "cache": true,
        "ttl": 60000
      }
    }
  ],
  "request": {
    "method": "GET",
    "path": "/command?header"
  },
  "response": {
    "body": []
  }
}
```

## Request

Request is a plugin to use request properties in response

- `headers:*header name*`: get any header from request
- `url`: get full request url with query params
- `path`: get only request path
- `query:*query param name*`: get any query param from request url

If the parameter is not found, the value will be used as is, without replacement.

```json5
{
  "plugins": [
    { "name": "request" }
  ],
  "request": {
    "method": "GET",
    "path": "/request/path?userName=John&kebab-case=value"
  },
  "response": {
    "body": {
      "accept": "#request:headers:accept#", // will by replaced by "application/json"
      "undefined-header": "#request:headers:undefined-header#", // will remain as is, because the header named "undefined-header" does not exist
      "url": "#request:url#", // will by replaced by "http://localhost:3000/request/path?userName=John&kebab-case=value"
      "path": "#request:path#", // will by replaced by "/request/path"
      "userName": "#request:query:userName#", // will by replaced by "John"
      "kebab-case": "#request:query:kebab-case#", // will by replaced by "value"
      "undefined-query-param": "#request:query:undefined-query-param#" // will remain as it is, because the parameter named "undefined-query-param" does not exist
    }
  }
}
```
