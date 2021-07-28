## Deployment Dependencies
Torus requires nodejs 15+ to be installed on the deployment machine. If nodejs is not available in the torus path, you can use the `NODE_PATH` environment variable to configure the path.

## Building a Release

Torus uses [elixir releases](https://hexdocs.pm/mix/Mix.Tasks.Release.html) for production deployments.

To create a release, execute the following:
```
mix local.hex --force
mix local.rebar --force
mix archive.install hex phx_new 1.5.9

mix deps.get --only prod
MIX_ENV=prod mix compile

yarn --cwd ./assets
npm run deploy --prefix ./assets
npm run deploy-node --prefix ./assets
mix phx.digest

MIX_ENV=prod mix release
```

You'll find the created release under `_build/prod/rel/oli`

Once a release has been created and deployed to whichever machine you intend to run it, you can
execute predefined release tasks as well as start/stop/daemonize the app. To perform any of these
though, you must first configure it using oli.env and then export those configurations to the current
shell environment

Configure Environment (**REQUIRED** before running any of the following)
```
set -a; source ./oli.env
```

Start
```
./oli/bin/oli start
```

Stop
```
./oli/bin/oli stop
```

Daemonize
```
./oli/bin/oli daemon
```

To learn more about these and other elixir release commands, see https://hexdocs.pm/mix/Mix.Tasks.Release.html

## Attach to remote iex shell of a running instance
```
./oli/bin/oli remote
```

You can also execute a single command using rpc
```
./oli/bin/oli rpc "IO.puts(:hello)"
```

See https://hexdocs.pm/mix/Mix.Tasks.Release.html#module-one-off-commands-eval-and-rpc for more information.

## Useful Release Tasks

### Migrate the database
```
./oli/bin/oli eval "Oli.ReleaseTasks.migrate"
```

### Reset the database

```
############################################################################################
## WARNING! The following command will wipe all data in the database. Please use caution! ##
############################################################################################
## reset the database (requires interactive confirmation)
./oli/bin/oli eval "Oli.ReleaseTasks.reset()"

## reset the database (no interactive confirmation for scripting purposes, you better know what you are doing)
./oli/bin/oli eval "Oli.ReleaseTasks.reset(%{ force: true })"
```

Other tasks defined in lib/oli/release.ex are also accessible in this way. You can also add more tasks to this file as needed.

## Systemd and autostart on reboot

You may want to configure torus as a systemd service to take full advantage of automatic start on reboot, logging, and other facilities.

Here is an example of `/etc/systemd/system/torus.service` configured as a systemd service
```
[Unit]
Description=torus

[Service]
ExecStart=/app/oli/bin/oli start
ExecStop=/app/oli/bin/oli stop


[Install]
WantedBy=multi-user.target
```

This will also require a duplicate of oli.env config file in `/etc/systemd/system/torus.service.d/torusenv.conf` in the format:
```
[Service]
Environment="HOST=mydomain.example.edu"
Environment="PORT=80"

```

## SSL Certificates

We recommend you run torus behind a proxy that support SSL termination and use that to manage SSL certificates. For convenience, a default certificate is provided by torus for development mode only but it is self-signed and therefore will show browser warnings when used.