
These instructions will set up and run a full Torus instance from 
source.  This is ideal for evaluation purposes and for limited 
development.

## Quick Start Steps

1. Install dependencies:
    - [Docker](https://www.docker.com/) and docker-compose

1. Clone the `oli-torus` repository

1. Initial setup
    ```
    $ docker-compose up -d postgres
    $ docker-compose run app mix ecto.create
    $ docker-compose run app mix ecto.migrate
    $ docker-compose run app mix run priv/repo/seeds.exs
    ```

1. Start Phoenix server
    ```
    $ docker-compose up -d && docker-compose logs -f
    ```
    > NOTE: Use Ctrl+c to exit log streaming and `docker-compose down` to stop the server.

1. Grep the logs for a line that has `oli_app     | your url is:` and open your web browser to that url
    ```
    $ docker-compose logs -f | grep "your url is:"
    ```

    You can also specify a static localtunnel subdomain using the `SUBDOMAIN` variable in `oli.env`
