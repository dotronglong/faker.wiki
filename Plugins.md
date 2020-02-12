## Delay

Allow to delay in sending response to client (in milliseconds)

```json
{
  "plugins": {
    "delay": 500
  }
}
```

## CORS

Send CORS headers along with response

```json
{
  "plugins": {
    "cors": true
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