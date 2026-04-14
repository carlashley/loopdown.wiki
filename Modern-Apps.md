## First Run
On the first run of Logic Pro X, or MainStage, the app will suggest the user installs three _essential_ content packs; these three packs are now considered the minimum required packs for either of these apps.

Installing these content packs does not seem to require administrator level access.

These packages contain an assortment of audio samples, loops, and plugin configurations, etc.

Once these packages have been installed, the app may then prompt for an additional dowload of packages, which are considered _optional_.

Any content from legacy versions of Logic Pro and/or MainStage is migrated as part of the first run of either of these new apps.

## New content distribution method
The content packs are distributed by Apple as an `.aar` (Apple Archive format) file; these are similar in concept to a `.zip` file (or other compressed file) and can be expanded/created with the inbuilt `aa` binary (this seems to appear in macOS 11 Big Sur).

The content, by default, is installed into the users `Music` folder under a folder called `Logic Pro Library.bundle`. A `.bookmark` file is installed to `~/Library/Application Support/com.apple.musicapps.content` called `Logic Pro Library.bookmark` which serves as a bookmark for either of the apps to find where the content is located.

The content can be installed to a centralised location (`loopdown` defaults to deploying it into `/Users/Shared/Logic Pro Library.bundle`) and for each user that logs into the Mac, their bookmark file can be copied into that bundle file to ensure the app can find the shared content when launched.

Thanks to ElliotD from the MacAdmins musicsupport channel for the discovery of the bundle file, the bookmark, and how to migrated the content and bookmark to a shared location for deploying in a 1:many scenario.

## Shared Content Between Apps
A number of the audio content packages are shared among the three apps. In some cases, a package will be required by both apps, and in others, a package might be required for one app, but not the other, etc.