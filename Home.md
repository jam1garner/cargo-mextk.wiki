Welcome to the cargo-mextk wiki!

Table of Contents:

1. [Installation](https://github.com/jam1garner/cargo-mextk/wiki/Installation)
2. [Getting Started](https://github.com/jam1garner/cargo-mextk/wiki/Getting-Started)
3. [Testing Mods](https://github.com/jam1garner/cargo-mextk/wiki/Testing-Mods)
4. [Project Anatomy](https://github.com/jam1garner/cargo-mextk/wiki/Project-Anatomy)

Basic usage:

```
cargo-mextk 0.3.1

USAGE:
    cargo mextk <SUBCOMMAND>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

SUBCOMMANDS:
    add-iso       Add an ISO to be managed
    build         Build the current crate targetting MexTK
    help          Prints this message or the help of the given subcommand(s)
    install       Install the current crate to the mod directory
    list          List all ISOs being managed
    new           Create a new mod from the mextk template
    remove-iso    Remove an ISO being managed by its id
    restore       Restore the extracted files for a given managed ISO provided its id
    run           Run the current crate targetting MexTK
```