# Detailed description of the repositories:
Glibc-packages has the `gpkg-dev` and `gpkg` repositories. Although they have similar names and almost similar summary contents, they differ in build methods and glibc packages.

## gpkg-dev
### Description
The main purpose of this repository is to compile and present the glibc-based `gcc` compiler (and its dependencies) and other compilation tools for compiling packages in the `gpkg` repository. The packages from the `gpkg-dev` repository are configured to compile on Linux distributions and run on Termux. Special attention is paid to the `glibc` package, since other packages depend on it. Therefore, this repository also plays an important role in package tests. For testing, the packages do not have a configured dependency on other packages and an architecture limitation, but for convenient use, all packages have a group configured as `gpkg-dev`.
### Usage in Termux
To use packages, you need to understand the following: what architecture the package is based on and what dependencies are needed (**note:** the latter must be taken into account if you are installing a specific package). Also, because packages are compiled on a Linux distribution, packages have hard links. Therefore, package installation must occur with `proot`. For example:
```bash
proot --link2symlink pacman -S gpkg-dev # installing all packages from the dpkg-dev repo
```
Thanks to `proot`, hard links are replaced with symbolic links, which allows you to install the package completely. If this is not done, then the command and other important files may not be installed.

## gpkg (note: not developed)
### Description
A repository that stores the final versions of `gpkg-dev` packages and other glibc-based packages. Packages from `gpkg` are compiled using packages (that's `gcc` and other compilation tools) from gpkg-dev. The packages are fully configured for normal and full use in Termux.
### Usage in Termux
**[NO INFORMATION BECAUSE IT IS NOT DEVELOPED]**