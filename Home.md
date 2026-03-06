# Getting Started with YigiTux

Welcome to YigiTux, a fake CLI terminal project written in C with Python-powered TUI tools. This guide will help you set up, build, and run YigiTux.

## Prerequisites

Before you start, make sure you have:

- GCC (GNU Compiler Collection) installed
- Python 3 installed
- A terminal (Linux, macOS, or Windows with WSL)

### Check versions

```bash
gcc --version
python3 --version
```

## Clone the Repository

```bash
git clone https://github.com/alpyigit7616/YigiTux.git
cd YigiTux
```

## Build YigiTux

Compile the project using both source files:

```bash
gcc main.c commands.c -o yigitux
```

Or use the build scripts:

```bash
# Linux
bash building-on-linux.sh

# Windows
building-on-windows.bat
```

## Run YigiTux

```bash
./yigitux
```

You should see the welcome banner and the prompt:

```
######################################
#                                    #
#            YIGITUX v1.4            #
#   Licensed under the MIT license.  #
#                                    #
######################################
yigitux-user-$
```

## Python TUI Tools

Some commands use Python-powered TUI tools. No extra packages needed — only built-in Python modules are used!

| File | Used by |
|------|---------|
| `yigitux_help.py` | `help` command |
| `yigitux_jokes.py` | `joke` command |
| `yigitux_makebros.py` | `makemailbro`, `makepasswdbro` commands |

Make sure these files are in the same directory as `yigitux`.

## Built-in Commands

| Command | Description |
|---------|-------------|
| `help` | Opens TUI help viewer |
| `about` | Show YigiTux version |
| `exit` | Exit the CLI |
| `echo` | Print text, e.g. `echo Hello YigiTux!` |
| `clear` | Clear the terminal screen |
| `time` | Show current system time |
| `random` | Generate a random number between 0–99 |
| `joke` | Opens TUI joke viewer |
| `hackmode` | Fake hacker logs |
| `notepad` | In-memory notepad |
| `makemailbro` | Generate an e-mail address |
| `makepasswdbro` | Generate a secure password |

**And more! Type `help` inside YigiTux to see all commands.**

## Example Usage

```
yigitux-user-$ echo Hello YigiTux!
Hello YigiTux!

yigitux-user-$ time
14:35:08

yigitux-user-$ random
Random number: 42

yigitux-user-$ fortune
Never give up on your projects!
```

## License

YigiTux is licensed under the MIT License. See the LICENSE file in the project root for full details.

## Author

**Yiğit ALP** — 2026 — Version 1.4

🌐 [yigit.phomeds.com](https://yigit.phomeds.com)