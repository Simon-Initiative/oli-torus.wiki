## Native method

1. Install pgvector extension as explained [here](https://github.com/pgvector/pgvector#installation)
2. Provide OPEN AI api keys in `oli.env` (they are needed for the DOT Bot). You will have to re-run `source oli.env` before running the server.


## Docker compose method

Docker compose now uses the `ankane/pgvector` postgres image so pgvector is included by default.

1. Simply start the docker compose postgres service.

```
docker compose up -d postgres
```

2. Provide OPEN AI api keys, explained above