# Getting Started with YigiTux

Welcome to YigiTux, a simple command-line interface project written in C. This guide will help you set up, build, and run YigiTux.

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
git clone https://github.com/alpyigit7616/YigiTux.git
cd YigiTux
```

## Build YigiTux
Compile the project using both source files:
```bash
gcc main.c commands.c -o yigitux
```

## Run YigiTux
Start the CLI by running:
```bash
./yigitux
```

You should see the welcome banner and the prompt:
`yigitux-user-$`

## Built-in Commands
Available commands:
- help — Show all commands
- about — Show YigiTux version
- exit — Exit the CLI
- echo — Print text, e.g., `echo Hello YigiTux!`
- clear — Clear the terminal screen
- time — Show current system time
- random — Generate a random number between 0–99
- **And +10 more commands. You can see all of them in README.md file**

## Example usage:
```
yigitux-user-$ echo Hello YigiTux!: Hello YigiTux!
yigitux-user-$ time: 14:35:08
yigitux-user-$ random: Random number: 42
```
## License
YigiTux is licensed under the MIT License. See the LICENSE file in the project root for full details.

## Author
Yiğit ALP — 2026
Version 1.3