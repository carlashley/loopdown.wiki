# Direct Deployment
Deploying the content packs directly from Apple is the standard mode that `loopdown` will operate in when using the `loopdown deploy` command.

When `loopdown deploy` is run, you will need to provide at least one of (or more) either `-e/--essential`, `-r/--core`, or `-o/--optional` to indicate which content should be installed.

If the `-a/--app` argument is not provided along with either one (or more) of either `garageband`, `logicpro`, or `mainstage`, the deployment mode will target any and all of those apps that have been installed.

The command will need to be run with `sudo` or it will fail.