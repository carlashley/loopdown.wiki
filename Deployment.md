## Deployment methods
Deploying Apple's audio content packages with this tool can be done one of several ways:
1. [Direct from Apple](Direct-Deployment)
1. [Caching Server](Caching-Server-Deployment)
1. [Local Mirror Deployment](Local-Mirror-Deployment)
1. [Managed Deployment](Managed-Deployment)

## Direct from Apple
This deployment method will pull the content packs from the Apple content pack host, there is no caching applied to this method, so it may take a significant amount of time to download all content packs (there is anywhere from approximately 2GB through to approximately 130GB of content to download depending on package selection). `loopdown deploy -h` for more information.

## Apple Caching Server
This deployment method will, like the direct method, pull content from the Apple content pack host, however it will use either an automatically discovered Apple Caching Server or use a manually provided one. Any content that has not already been cached will automatically get cached to that server, and any subsequent requests for that content pack will be delivered from that cache, this can help save a significant amount of external traffic for low bandwidth environments. `loopdown deploy -h` for more information.

## Local Mirror Deployment
This deployment method relies on having the content packs downloaded and then hosted on a local server (HTTPS only); the `loopdown download` argument can be used to download the content with the same directory structure as the original source, which can then be copied as is to the server. See `loopdown download -h` and `loopdown deploy -h` for more information.