# Managed Deployment via MDM or DDM
The Swift version of `loopdown` supports (in theory) an MDM profile targeting the `com.github.carlashley.loopdown` domain as a configuration of which content and apps to deploy content for.

This managed deployment mode must be invoked using `loopdown deploy --managed` - see `loopdown deploy -h` for more information.

When this managed deployment mode is called and no configuration data exists, a number of sane defaults are used to deploy content, these are:
- ignore all arguments other than `-n/--dry-run`, `--cache-auto-retries`, `--cache-retry-delay`, and `--log-level`
- default to deploying content for all installed apps
- default to deploying only the essential/core content for apps
- default to using `-c/--cache-server auto` if no mirror server or caching server is provided
- installs modern content packs to `/Users/Shared/Logic Pro Library.bundle`