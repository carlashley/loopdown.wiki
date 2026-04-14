# Deployment methods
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

# Modern Logic Pro (v12+) and MainStage (v4+) Notes
With the release of Logic Pro 12.x and MainStage 4.x, deployment methods have changed.

It is no longer possible to remove the Mac App Store receipt file from the app bundle and re-package it for distribution as the apps will check for a valid app store purchase. The recommended distribution method is to use Volume Purchasing and MDM app distribution.

After content has been deployed to a centralized location (`loopdown` defaults to deploying it into `/Users/Shared/Logic Pro Library.bundle`), a bookmark from each user account (`~/Library/Application Support/com.apple.musicapps.content/Logic Pro Library.bookmark`) will need to be copied to the relevant `.bundle` file to ensure that the installed content packs can be discovered when the apps are launched by the user.

For example, if the content packs have been deployed to `/Users/Shared/Logic Pro Library.bundle`:
```
[jappleseed@infiniteloop]: /bin/cp ~/Library/Application Support/com.apple.musicapps.content/Logic Pro Library.bookmark /Users/Shared/Logic Pro Bundle.bundle/
```

One of the suggested methods of handling this `.bookmark` file is to create a LaunchAgent that copies the file during the user login process to the relevant directory.

It is also advised to inhibit the ability to delete the bundle directory (and contents) to stop users accidentally or deliberately removing content.

## Keeping Content Updated
After any future updates of Logic Pro 12.x and/or MainStage 4.x, it may be necessary to re-run `loopdown deploy` with the `-f/--force` flag as at present time, there is no known way to determine which content needs updating if it has already been installed.


# Special Thanks
Thanks to ElliotD from the MacAdmins musicsupport channel for the discovery of the bundle file, the bookmark, and how to migrated the content and bookmark to a shared location for deploying in a 1:many scenario.