This page relates to the executable standalone version of RSC.

# Installation
RSC can be installed in three different ways:
## Download
Take a look at the [Releases](https://github.com/asmoaesl/rsc/releases) page. If you're on Windows, download `rsc.exe` to some place in your computer. You can run it by double-clicking it or making a shortcut to it on your desktop. If you're on Linux and you don't have an available binary, I'm sure you know what to do. (Hint: ⏬)

## Compile Using Cargo Crates
1. [Install the Cargo package manager for Rust](https://www.rust-lang.org/en-US/install.html)
2. Open Powershell or Bash
3. Type `cargo install rsc --features=build-binary` then hit the return key
4. After installation, open RSC by entering `rsc` into Powershell or Bash

## Compile from Source Using Cargo
1. [Install the Cargo package manager for Rust](https://www.rust-lang.org/en-US/install.html)
2. Download master branch code as a `.zip`/`.tar.gz` file.
3. Extract `.zip`/`.tar.gz` file into an empty folder.
4. Open Command Prompt, Powershell, or Bash and navigate to the folder
5. `cargo install --path . --features=build-binary`
6. After installation, open RSC by entering `rsc` into your terminal

# Command-line options
You can access option information by starting RSC with the option "help", such as:
```sh
$ rsc help
```

# Use
RSC will open to a single input dialog with an arrow pointing to the right. Here you just enter a mathematical expression and it will attempt to calculate it and print the result. The expression can include spaces.
```
>2 + 2
4
>3(3)
9
>sqrt 4
2
```
Similarly, you can exit RSC by entering "exit" or "quit" at the dialog.