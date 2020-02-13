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

```json
{
  "plugins": [
    {"name": "random"}
  ],
  "request": { /* */ },
  "response": {
    "body": [
      {
        "id": "#random:int:min=1000&max=9999#",
        "name": "#random:name:male=true#",
        "age": "#random:int:min=10&max=100#",
        "email": "#random:email#"
      },
      {
        "id": "#random:int:min=1000&max=9999#",
        "name": "#random:name:female=true#",
        "age": "#random:int:min=10&max=100#",
        "email": "#random:email#"
      }
    ]
  }
}
```

## Timestamp

This is a plugin to reflect current timestamp

```json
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