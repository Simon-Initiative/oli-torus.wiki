## Deployment Dependencies

### PostgreSQL Database
A running instance of PostgreSQL 9 or later. The configured user must have database create permissions for initial setup. Alternatively, the database can be manually created and use the `Oli.ReleaseTasks.migrate_and_seed()` command instead of `Oli.ReleaseTasks.setup()` in the instructions below.

### NodeJS
Torus requires nodejs 15+ to be installed on the deployment machine. If nodejs is not available in the torus path, you can use the `NODE_PATH` environment variable to configure the path.

## Building a Release

Torus uses [elixir releases](https://hexdocs.pm/mix/Mix.Tasks.Release.html) for production deployments.

A release can be created by executing the following script. This will compile a release for the system architecture in which it is executed:
```
RELEASE_SHA=$(git rev-parse --short HEAD)
.github/actions/phoenix-builder/entrypoint.sh $RELEASE_SHA
```

You'll find the created release under `_build/prod/rel/oli`

Once a release has been created and deployed to whichever machine you intend to run it, you can
execute predefined release tasks as well as start/stop/daemonize the app. To perform any of these
though, you must first configure it using oli.env and then export those configurations to the current
shell environment

Create configuration file. Copy examples from [oli.example.env](https://github.com/Simon-Initiative/oli-torus/blob/master/oli.example.env). Make sure to set DATABASE_URL and other variables required for production.
```
vi ./oli.env
```

Configure Environment (**REQUIRED** before running any eval or iex commands)
```
set -a; source ./oli.env
```

Initialize Database
```
./oli/bin/oli eval "Oli.ReleaseTasks.setup()"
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

All of the following tasks require environment configs before running:
```
set -a; source ./oli.env
```

### Initial setup
Create, migrate, and seed the database before first run
```
./oli/bin/oli eval "Oli.ReleaseTasks.setup"
```

### Migrate the database
After a new release is deployed, it is a good idea to run this task to apply any migrations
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

Other tasks defined in `lib/oli/release.ex` are also accessible in this way.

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

## AppSignal
APM for Ruby, Elixir & Node.js that includes error, performance, host, dashboards, anomalies and uptime monitoring. By default it is disabled and is not required for application to run. However, you can choose to activate AppSignal by adding the following ENV variables:
```
APPSIGNAL_OTP_APP="oli"
APPSIGNAL_PUSH_API_KEY="your-push-api-key"
APPSIGNAL_APP_NAME="Torus"
APPSIGNAL_APP_ENV="prod"
```