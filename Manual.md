# User Manual

This wiki page contains all the commands for `osp`.

*If you were looking for how to develop a package/shipment, look to [Make a Package](https://github.com/spartanproj/OSP/wiki/Make).*

For more concise help, run `osp -h`.

## Install OSP

Refer to the [installation guide](https://github.com/spartanproj/OSP/wiki/Install).

In brief, run this command to install `osp`:

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/spartanproj/OSP/main/install.sh)"
```

## Use OSP

OSP is quite easy to use. To actually use it, there are a few simple commands as outlined below.

### In brief

Here are the commands as outlined in `osp -h`:

>Usage: osp [options] [name] [path-to-os]
>
> **Arguments:**
>
>  osp -s|--shipment install|search|info|upgrade [/path/to/os]    Manipulate a shipment (group of packages)
>
>**Package manipulation:**
>
>  osp search TEXT    Searches for a package
>  osp info PACKAGE    Tells you some info about a package
>  osp install PACKAGE /path/to/os    Install a package
>  osp update    Update osp
>  osp upgrade [PACKAGE]    Upgrade a package
>
>**Debugging:**
>
>  osp install PACKAGE /path/to/os --debug    Install a package with all the logs
>
>**Help:**
>
>  osp -h|--help    Displays this help menu
>

Here is the same, but in more detail:

### Shipments and Packages

Shipments are, as they suggest, a group of packages.

Packages are, as they suggest, a piece of software that is installed into NerdOS.

For example, `marvin-adventures` is a package. It is a story-based game that installs a game and creates a link in the kernel.

However, `extra-games` is a shipment. It contains `marvin-adventures` as well as a host of other games. Shipments work differently from packages and are, in essence, a simple list of packages.

### Installing packages

From now on, packages and shipments will be collectively referred to as 'packages'.

To install a package, use the following syntax:

```shell
osp install <package> /path/to/os
```

> Note: when specifying the path to your NerdOS, specify the root directory (if you cloned the git repository, that would be `os`.)

To install a shipment, use the following syntax:

```shell
osp -s install <shipment> /path/to/os
```

> Note: community shipments are not tested and may cause conflicts. Instead of creating an issue about it, maybe try fixing it yourself and publishing or making a PR with your fix.

For developers, use the `--debug` tag to install a package with all those sweet, juicy logs:

```shell
osp -s install <shipment> /path/to/os --debug
```

### Find info and search for packages

To find and get info about packages, use the following commands:

```shell
osp search PACKAGE
```

```shell
osp info PACKAGE
```

### Updating OSP

By default, OSP looks for updates every time you run it.

However, to manually look for updates, run:

```shell
osp update
```

### Upgrading packages

Run:

```shell
osp upgrade [PACKAGE]
```

To upgrade only a single package, specify a package after `upgrade`. If left blank, it automatically looks for updates to all packages installed.

### Help

Just in case you needed the help, either run OSP with no arguments or run this:

```shell
osp -h
```

## Inspiration

A lot of inspiration came from the macOS and Linux package manager, [brew](https://brew.sh), including styles and their layout.

OSP is coded using Python.