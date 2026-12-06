# flactty releases

Release builds of flactty, an Android music downloader. The app checks this
repository's releases when it starts and offers each new version as an
in-app update.

Each release has one asset, `flactty-<version>-arm64.apk`. GitHub lists its
SHA-256 digest, and the app checks the download against it before installing.

flactty is based on Mornye (LGPL-3.0-only).
