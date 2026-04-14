# Local Mirror
Content can be downloaded for creating your own mirror (to improve speed). To ensure clients can correctly access any mirrored content, the download process will replicate the paths of the `audiocontentdownload.apple.com` host.

A new requirement in `loopdown` is that all traffic must be HTTPS, therefore the local mirror must support HTTPS.

When adding this content to your local HTTPS mirror, you must ensure the directory structure remains identical.

Use the `download` method (see `loopdown download -h` for more information) to create a local copy of the content for publishing to your own HTTPS mirror.