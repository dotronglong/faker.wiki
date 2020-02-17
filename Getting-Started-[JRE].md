## Installation

If you don't have java installed. You will need to download and install [here](https://www.java.com/en/download)

```bash
bash -c "$(curl -sSL https://raw.githubusercontent.com/dotronglong/faker/master/install.sh)"
```

## Getting Started

Create a folder `mocks` and put below content to file `mocks/users.json`

```json
{
  "request": {
    "method": "GET",
    "path": "/v1/users"
  },
  "response": {
    "body": [
      { "id": 1, "name": "John" },
      { "id": 2, "name": "Marry" }
    ]
  }
}
```

Next, run this command to start faker

```bash
fakerio -s ./mocks
```

* It's done. You can test your API right away.

```bash
curl -i http://localhost:3030/v1/users
```

And result should be

```text
HTTP/1.1 200
Content-Type: application/json;charset=utf-8
Content-Length: 48
Date: Tue, 27 Nov 2018 14:25:34 GMT

[{"name":"John","id":1},{"name":"Marry","id":2}]
```