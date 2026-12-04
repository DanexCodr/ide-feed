Hey everyone, we are [Scrumplex](https://github.com/Scrumplex) and [yayayayaka](https://github.com/yayayayaka), the release managers of the newest release of NixOS. We are very proud to announce the public availability of NixOS 26.11 “Zokor”.

NixOS is a Linux distribution. Its underlying package repository Nixpkgs can also be used on other Linux systems and macOS with the Nix package manager.

This release will receive bugfixes and security updates for seven months (up until 2027-06-30).
The old release 26.05 “Yarara” is now officially deprecated and will reach its end-of-life and stop receiving security updates after 2026-12-31.

The 26.11 release was made possible due to the efforts of **3348** contributors, who authored **73910** commits since the previous release.

## Highlights

Our vast and routinely maintained set of packages has also been updated. This release of Nixpkgs

- Added 8486 new packages
- Updated 23965 existing packages
- Removed 3098 outdated packages, in an effort to keep the package set maintainable and secure.

In addition to packages from Nixpkgs, the NixOS Linux distribution also features composable configuration modules and integration tests for distributed systems.
This release of NixOS

- Added 135 new modules and 2276 configuration options
- Removed 36 outdated modules and 759 configuration options.

### GNOME 51

GNOME has been updated to version 51 “A Coruña”, improving graphics technologies and performance. Refer to the [release notes](https://release.gnome.org/51) for more details.

### C compilers

GCC has been updated to version 16. LLVM remains at version 21.

## Special Thanks

We want to personally thank

- raf and Ross George for editorializing the release notes
- Yohann Boniface for the release logo
- The NixOS infrastructure team for their dutiful tending to our build infrastructure
- The Nixpkgs staging team for supporting our staging cycles and the patient fixing of many build errors.

We also want to thank all contributors who made this release possible!

## Reflections and closing

We are grateful for the opportunity to support the community as release managers and to learn about and participate in the release process. Seeing all the contributors working in their area of the project to improve it has been an exciting experience. We would like to thank everyone in the community for that. We are looking forward to the next release, NixOS 27.05 “Axolotl”.