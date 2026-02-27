# Getting Started with CLI-OS

Welcome to CLI-OS, a simple command-line interface project written in C. This guide will help you set up, build, and run CLI-OS.

## Prerequisites
Before you start, make sure you have:

- GCC (GNU Compiler Collection) installed

- A terminal (Linux, macOS, or Windows with WSL)

## Check GCC version
```bash
gcc --version
```

## Clone the Repository
Clone the repo and navigate into it:
```bash
git clone https://github.com/yourusername/CLI-OS-v1.1.git
cd CLI-OS-v1.1
```

## Build CLI-OS
Compile the project using both source files:
```bash
gcc main.c commands.c -o cli-os
```

## Run CLI-OS
Start the CLI by running:
```bash
./cli-os
```

You should see the welcome banner and the prompt:
`yigit-$`

## Built-in Commands
Available commands:
- help — Show all commands
- about — Show CLI-OS version
- exit — Exit the CLI
- echo — Print text, e.g., `echo Hello CLI-OS`
- clear — Clear the terminal screen
- time — Show current system time
- random — Generate a random number between 0–99

## Example usage:
```
yigit-$ echo Hello CLI-OS: Hello CLI-OS
yigit-$ time: 14:35:08
yigit-$ random: Random number: 42
```
## License
CLI-OS is licensed under the MIT License. See the LICENSE file in the project root for full details.

## Author
Yiğit ALP — 2026
Version 1.1