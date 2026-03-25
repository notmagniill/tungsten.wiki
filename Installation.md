Tungsten can be installed in various different ways.

## Rokit, Aftman or Foreman
You can install Tungsten with these three package managers (they work similarly) by running:
```
rokit | aftman | foreman add notmagniill/tungsten
```
Remember to change the command to whatever you are installing Tungsten with.
## Cargo
Installing with Cargo requires Rust to be installed. If you don't have it, grab it from
[rust-lang.org](https://www.rust-lang.org/learn/get-started).

Once Rust is installed, run:
```
cargo install tungsten-cli
```
> [!NOTE]
> The package is named `tungsten-cli` on crates.io since `tungsten` was already taken.
> Once installed, you use it as `tungsten` in your terminal.

## Verify Installation

To verify if Tungsten was installed correctly, run this command:
```
tungsten --help
```