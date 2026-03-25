# Installation methods
Tungsten can be installed in various different ways.

## [Mise (mise-en-place)](https://mise.jdx.dev/)
You can install Tungsten with Mise by running:
```
mise install github:notmagniill/tungsten
```
You can then run this command when you want to use it for your projects:
```
mise use github:notmagniill/tungsten
```

## [Rokit](https://github.com/rojo-rbx/rokit)
You can install Tungsten with Rokit (and [Aftman](https://github.com/LPGhatguy/aftman) too) by running:
```
rokit add notmagniill/tungsten
```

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

# Verifying the installation

To verify if Tungsten was installed correctly, run this command:
```
tungsten --help
```