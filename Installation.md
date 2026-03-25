# Installation Methods
**Tungsten** is designed to be flexible and can be installed through several popular package managers. Choose the method that best fits your existing workflow.

> [!NOTE]
> The list may grow over time as **Tungsten** gets added to other package managers.

## [Mise (mise-en-place)](https://mise.jdx.dev/)
Mise is a polyglot tool manager that can handle **Tungsten** directly from GitHub.

To install and activate **Tungsten** in your current directory:
```bash
mise use github:notmagniill/tungsten
```

## [Rokit](https://github.com/rojo-rbx/rokit) & [Aftman](https://github.com/LPGhatguy/aftman)
Both Rokit and Aftman are toolchain managers widely used in the Roblox ecosystem. 

They function similarly; simply run the command for the tool you have installed.
### For Rokit
```bash
rokit add notmagniill/tungsten
```

### For Aftman
```bash
aftman add notmagniill/tungsten
```

> [!TIP]
> Which one should I use?
> These tools are alternatives to one another. You only need to run the command for the specific package manager you are currently using for your project.

## [Foreman](https://github.com/Roblox/foreman)
If you are using Foreman, you can add Tungsten to your `foreman.toml` file under the `[tools]` section:
```toml
[tools]
tungsten = { github = "notmagniill/tungsten", version = "^0.1.0" }
```

After updating your configuration, run:
```bash
foreman install
```

## [Cargo](https://www.google.com/search?q=https://crates.io/crates/tungsten-cli)
Installing via Cargo requires the Rust toolchain. If you don't have it, you can get it at [rust-lang.org](https://www.rust-lang.org/learn/get-started).

To install the **Tungsten** CLI globally:
```bash
cargo install tungsten-cli
```

> [!IMPORTANT]
> The package is named `tungsten-cli` on [crates.io](https://crates.io) because the name `tungsten` was already reserved for an outdated game framework.
> However, once installed, the command you use in your terminal is simply `tungsten`.

# Verifying the Installation
After running your chosen installation command, ensure that the **Tungsten** binary is correctly linked to your path by checking the help menu:

```bash
tungsten --help
```

If the installation was successful, you should see a list of available commands and global options.