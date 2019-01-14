## Docker

```bash
docker run --rm -p 3030:3030 -v /path/to/your/mocks/folder:/app/mocks dotronglong/faker:stable
```

## Docker Compose

```yaml
version: '3.1'
services:
  faker:
    image: dotronglong/faker:stable
    volumes:
      - /path/to/your/mocks/folder:/app/mocks
    ports:
      - "3030:3030"
```

then start `docker-compose`

```bash
docker-compose up -d
```