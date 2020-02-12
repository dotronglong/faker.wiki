## Delay

Allow to delay in sending response to client (in milliseconds)

```json
{
  "plugins": {
    "delay": 500
  }
}
```

## Random

Random is a plugin to generate random data

```json
{
  "plugins": {
    "random": true
  },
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
  "plugins": {
    "timestamp": true
  },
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