Starting with new tooling can be a pain, so let's walk through the first steps of working with a cargo-mextk project!

## Initial Setup

Most of the initial setup is handled by cargo-mextk itself (namely installing most needed files/programs). However it isn't quite legal to distribute Nintendo's intellectual property, so you'll need to provide your own Melee v1.02 ISO. If your ISO is an NKIT ISO, you'll need to use [NKIT to convert to a standard ISO](https://wiki.gbatemp.net/wiki/NKit) (if you have a '.gcm' iso, that is the same as a normal iso). If you're unsure, just proceed and if you hit an error, try and convert from nkit's format.

All you need to do to add your ISO to cargo-mextk is:

```
cargo mextk add-iso path/to/melee.iso
```

(tip: most terminals support dragging and dropping files into them and it will insert the path of the dragged folder/file)

To make sure it was added, run the following command to see what ISOs you have added:

```
cargo mextk list
```

And you should see approximately the following output if all is successful:

```

  Image ID   Name                    Size      Path
-------------------------------------------------------------------------------
  GALE01_v2  Super Smash Bros Melee  1.36 GiB  /home/jam/.mextk/iso/GALE01_v2

```

Now time to actually create/build a project!

## Project Creation

First up, we need to create a project. I'd recommend having a clean folder for all your projects. Once you know where you'd like to create your project, open the command prompt from within the folder. This can be done by opening a command prompt and `cd`'ing (**c**hange **d**irectory) into it:

```
cd path/to/folder
```

Alternatively, some file browsers provide a right click (or shift+right click) option to "open terminal here".

Once you're in your workspace, use the following command to create a new mextk project:

```
cargo mextk my_new_project
```

(where `my_new_project` can be called whatever you want).

Next up, `cd` into your project:

```
cd my_new_project
```

and if you want to build it, use:

```
cargo mextk build
```

and you should see something like this:

```
   Compiling mextk-libc v0.1.0 (/home/jam/dev/melee/mextk-rs/mextk-libc)
   Compiling mextk-sys v0.1.0 (/home/jam/dev/melee/mextk-rs/mextk-sys)
   Compiling mextk-hello-world v0.1.0 (/home/jam/dev/melee/mextk-rs/mextk-hello-world)
    Finished release [optimized] target(s) in 9.83s
saving /home/jam/dev/melee/mextk-rs/target/powerpc-unknown-linux-gnu/release/deps/PlFx.dat...

Sucessfully Compiled and Converted to DAT!
```

where, in this case, `/home/jam/dev/melee/mextk-rs/target/powerpc-unknown-linux-gnu/release/deps/PlFx.dat` is the dat file that has been built.

Next up, actually testing your mod!