# cookielab/slim

This container image is base image for all slim variants of cookielab images.

On top of original slim image it contains user `container` with _uid_ `1987`.
And work dir is set to `/container` with is also home dir of `container` user.

## Release

Renovate opens a pull request when Debian releases a new point version
(`debian_version` in `.github/workflows/container.yml`). After the merge,
make a release with the tag `<debian_version>.0`, for example `13.8.0`.
The third number is a rebuild counter: to rebuild the same Debian version
(security updates), increase it, for example `13.8.1`.
Renovate does not open pull requests for a new major version. Change
`debian_version` and `debian_codename` by hand.
