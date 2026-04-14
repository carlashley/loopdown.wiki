# Caching Server Deployment
If your network has an Apple Cache server, `loopdown` can use this to help facilitate quicker deployment of the content packs.

The supported modes are either auto-discovery of the caching server, or by providing the specific caching server address.

The auto-discovery mode is flagged slightly differently depending on whether the Python or Swift version of `loopdown` is used, so please see `loopdown deploy -h` for specific arguments.

When the auto-discovery mode is used, a best-effort approach is made to detect the caching server, if no server can be found or there is ambiguous/missing data, the deployment mode reverts to using the Apple servers directly. The caching server must be discoverable by `AssetCacheLocatorUtil` in order for the auto-discovery mode to work.

You can provide the specific server address (as `http://ip_address:port`, for example: `http://10.10.10.10:45683`); please see `loopdown deploy -h` for the specific details.

To find the correct IP address and port to use for the manually specified caching server, please use `AssetCacheLocatorUtil` on a Mac and note the details are reported in the output of that command.
