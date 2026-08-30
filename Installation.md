# Installation

### Prerequisites

- **C++17 compiler** (clang++ or g++)
- **Flex** (lexer generator)
- **Bison** (parser generator)
- **unixODBC + database driver** (only if using embedded SQL)

### macOS (Homebrew)

```bash
brew install flex bison

# For embedded SQL support:
brew install unixodbc
# Plus a database driver (see Database Connections section)
```

### Linux (Debian/Ubuntu)

```bash
sudo apt install flex bison g++

# For embedded SQL support:
sudo apt install unixodbc-dev
# Plus a database driver (see Database Connections section)
```

### Windows (MSYS2/MinGW)

1. Install [MSYS2](https://www.msys2.org/) and open the **MINGW64** shell.

```bash
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-flex mingw-w64-x86_64-bison make
```

Windows has a built-in ODBC driver manager, so `unixODBC` is not needed. Database ODBC drivers are installed via MSI installers and configured through the **ODBC Data Source Administrator** (search "ODBC" in the Start menu). See [Database Connections](Database-Connections) for driver-specific setup.

> **Note:** You can also build with Visual Studio using [winflexbison](https://github.com/nicehash/winflexbison). Install via `choco install winflexbison` or download from the GitHub releases page. You'll need to adjust the `FLEX` and `BISON` paths in the Makefile or create a CMake/MSBuild project.

### Build

**macOS / Linux:**
```bash
git clone <repo-url>
cd rpg_compiler
make
```

**Windows (MSYS2 MINGW64 shell):**
```bash
git clone <repo-url>
cd rpg_compiler
make
```

This produces the `rpgc` executable.

### Install (optional)

To install OpenRPG system-wide:

```bash
sudo make install              # installs to /usr/local/bin
make install PREFIX=~/.local   # or install to ~/.local/bin (no sudo needed)
```

This installs:
- `rpgc` binary to `$PREFIX/bin/`
- Runtime headers to `$PREFIX/share/rpgc/runtime/`

When compiling RPG programs, OpenRPG automatically finds the runtime headers — it checks relative to the binary, the current directory, and the install prefix.

To uninstall:
```bash
sudo make uninstall
```
