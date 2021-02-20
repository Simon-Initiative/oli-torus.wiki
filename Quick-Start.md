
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

## Troubleshooting

### Error: ENOSPC: System limit for number of file watchers reached

If you see the following error in the logs:
```
oli_app     | Error from chokidar ... Error: ENOSPC: System limit for number of file watchers reached, watch ...
```

You should increase your host system's inotify max_user_watches using the following commands:
```bash
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf

# verify the change
sudo sysctl -p
```