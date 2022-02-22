## Building a Release

Torus recommends using [elixir releases](https://hexdocs.pm/mix/Mix.Tasks.Release.html) for production deployments.

A release can be created by executing [the following script](https://github.com/Simon-Initiative/oli-torus/blob/master/.github/actions/torus-builder/entrypoint.sh) in the oli-torus repository with a current git commit SHA set to `RELEASE_SHA`. This will compile a release for the system architecture on which it is executed:
```
RELEASE_SHA=$(git rev-parse --short HEAD)
.github/actions/phoenix-builder/entrypoint.sh $RELEASE_SHA
```

You'll find the newly built release under `_build/prod/rel/oli`. This can be zipped and deployed however you see fit (e.g. sftp, S3 and curl, etc.). The release will contain all the necessary binaries to run Torus including the Erlang RunTime System and the BEAM virtual machine except for NodeJS, which is expected to be installed on the target and available in the torus user's `PATH`. For more information on setting up a production environment, refer to the [Setting Up a Production Server](https://github.com/Simon-Initiative/oli-torus/wiki/Setting-Up-A-Production-Server) guide.

Once a release has been created and deployed to the target machine where you intend to run it, you can
execute predefined [release commands including start/stop/daemonize the app](Setting-Up-a-Production-Server#command-reference).
To perform any of these though, you must first source the `oli.env` configuration into the current shell to configure the environment.

Configure Environment (**REQUIRED** before running any eval or iex commands)
```
set -a; source ./oli.env
```

Stop the server
```
./oli/bin/oli stop
```

unzip the release
```
# remove old deployment, if one exists
rm -rf ./oli/

unzip oli.zip -d oli
chmod -R +x ./oli

# cleanup release zip
rm -rf ./oli.zip
```

Migrate and Seed Database
```
./oli/bin/oli eval "Oli.ReleaseTasks.migrate_and_seed"
```

Restart the server
```
./oli/bin/oli daemon
```

