# Making packages and shipments for OSP

Making packages and shipments for OSP is a regulated process that ensures ease-of-use for the user.

## Packages

Packages must contain: *(this list is not complete)*

- Modification to the kernel (or safer option in the future)
  - Simple packages should only add a value that executes your program.
- Some kind of external file that is added in that gives the extension its functionality
- an `install.sh` file that runs when the package is installed

For specific file structures, none is needed because your install script accommodates for this.

### Your install script

Your install script **must** have/do:

- the correct syntax for OSP
- move the files into their necessary places and make all the changes that are needed

#### OSP syntax

Your file will be invoked like this:

```shell
/your/install.sh /path/to/os
```

Note that is does not evoke it via `/bin/bash` to ensure compatibility.

Only one argument is used, and that is the root path to their NerdOS installation.

A way to find the path that is specified is simply to use `$1` in your bash file.

#### Script standards

Your script must at least run on Debian-based distros.

If you can, make support for other Linux distros, and if you want to, macOS. (Though macOS support is recommended as it has support for NerdOS).

Your script should include:

- A shebang at the start of the file, either `#!/bin.bash` or `#!/usr/bin/env bash`.

> A quick note: the first shebang gets full support of all of bash's features.
>
> The second ensures compatibility if `bash` is not installed in `/bin`.

- If possible, comply to `bash` standards.
  - For example, place variables in speech marks in correct spaces to prevent globbing.
  - A good VSC extension called `shellcheck` inplements `bash` linting into VSC.
- Structure your code neatly.
- Make your script tell the user what it is doing, for example `Copying files`.

> Sidenote: to make your scripts colourful, use these escape characters (copied from Brew):
>
> ```bash
>if [[ -t 1 ]]
>then
>    tty_escape() { printf "\033[%sm" "$1"; }
>else
>    tty_escape() { :; }
>fi
>tty_mkbold() { tty_escape "1;$1"; }
>tty_blue="$(tty_mkbold 34)";
>tty_red="$(tty_mkbold 31)";
>tty_bold="$(tty_mkbold 39)";
>tty_reset="$(tty_escape 0)";
>```
>
> To use this, echo like this:
>
> ```bash
> echo "${tty_bold}${tty_red}Hi!${tty_reset}"
> ```
> Make sure to use `tty_reset` to not make all of your echoed text bold and red.

- Do not half-bake your script.
  - This always leads to more errors in the future.

### Your actual code

For this, we don't really care as long as the files are copied into the correct spaces in your shell script.

To make this process more handy for you, however, you should use a folder structure similar to NerdOS'.

Also follow these tips:

- Place your kernel modifications in a seperate file
- Make your package have the least amount of files it can have so that the user's folders are not cluttered and errors are hard to trace
- Do not use `scanf`

Follow these general coding tips:

- Place your functions in (basically) chronological order.
  - This means that tracing errors is easier for the user.
- Comment your code (even just a little bit).
- Do not make unnecessary changes.
- Do not modify the entire kernel.
- Try not to leave security vulnerabilities
- Try to make your program perform as fast as possible to not slow down the system

### Your modifications to `package.json`

When you finish your package (yay!) and want to upload it, follow these steps and guidelines.

#### Changing the JSON file

All packages must be located in `packages`.

As you are a community member, place your changes in the "community" category.

All packages should have JSON similar to this:

```json
"PACKAGE_NAME": {
    "fullName": "community/PACKAGE_NAME",
    "id": <we will change this>,
    "version": "SEMANTIC_VERSIONING",
    "author": "AUTHOR",
    "description": "DESCRIPTION",
    "link": "LINK_TO_REPOSITORY_OR_WEBSITE",
    "script": "LINK_TO_INSTALL.SH",
    "files": [
        "WHICH_FILES_YOUR_GAME_CHANGES"
    ]
}
```

For the description, a fairly simple one is fine. Aim for 50 characters.

___

Once you have made your changes, make a PR on the `osp-packages` repository. Allow maintainers to edit your changes so that we can add in an ID to your package.

Any bogus changes or changes deemed to not work will be discarded.

## Shipments

Shipments have no install scripts, instead they only have JSON changes.

Your changes should look similar to the package changes, but slightly different. Take a look at this example:

```json
"SHIPMENT_NAME": {
    "fullName": "community/SHIPMENT_NAME",
    "id": <we will change this>,
    "version": "SEMANTIC_VERSIONING",
    "author": "AUTHOR",
    "description": "DESCRIPTION",
    "link": "LINK_TO_REPOSITORY_OR_WEBSITE",
    "packages": [
        "ALL_YOUR_PACKAGES_EXACT_NAME"
    ]
}
```

Place your changes inside the "community" folder of "shipments", and as said above, make a PR allowing us to change it.

**Thanks for contributing to the package index!**