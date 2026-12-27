ev3dev-base-files
=================

This Debian package contains the ev3dev branding. It replaces these files of
Debian's `base-files` package:

* `/etc/issue`, `/etc/issue.net` and `/etc/motd`: the text at login
* `/usr/lib/os-release`: the name and version of the operating system
* `/etc/dpkg/origins/default`: the vendor, for tools that build packages

It also adds settings for apt:

* `00ev3dev`: use the packages from the ev3dev archive, even if Debian has a
  newer version
* `99no-translations` and `99no-pdiffs`: download less and use less memory in
  `apt update`

The new files are in [src](src). Update them and the version of `base-files` in
[debian/control](debian/control) for each new Debian release. See also Debian's
[guidelines for derivatives](https://wiki.debian.org/Derivatives/Guidelines).
