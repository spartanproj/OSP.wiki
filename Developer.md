# Developer Notes

This wiki page outlines the notes for developers who want to know more about how `osp` works.

## Building OSP

OSP uses `nuitka` to build. Their website can be found [here](https://nuitka.net).

### How the script builds OSP

OSP build using `--standalone`. This means that the files are not in one executable, but in a folder.

Here is a rough tree:

```
main.build
    <libraries in C>
main.dist
    main.bin
    <python modules>
```

There is a significant performance increase by using `--standalone` from my tests as `--onefile` has to unzip the files into a temp folder.

---

When building from source, `--onefile` can be used. Their user manual says that:

> When that is working, you can use the onefile mode if you so desire.
>
> `python -m nuitka --onefile program.py`
>
> This will create a single binary, that extracts itself on the target, before running the program. But notice, that accessing files relative to your program is impacted, make sure to read the section Onefile: Finding files as well.

## How the program is structured

For every command, there is a file.

`main.py` simply calls these functions inside these files.

### Why no classes?

The files *are* the classes (kind of). It would be annoying to have to type out `install.install.install_package()` instead of just `install.install_package()` which is still a pain to type.

## Aims

- Get all the things in the help working (they are not all working yet)
- Use only built-in Python modules (though this may soon change)
  - A benefit of this is that `nuitka` does not have any trouble
  - Another is that no random packages have to be installed upon installation