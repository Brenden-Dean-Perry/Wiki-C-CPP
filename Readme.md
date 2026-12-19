# C and C++ project wiki

Dec 19, 2026 · @DeepSigma

A C or C++ project is a folder with source files and a build description, most commonly a `CMakeLists.txt`. This wiki is a getting-started reference for people new to C and C++. Read it top to bottom once: what a build does, which toolchain to pick, how to install it, a first project, then mixing C with C++. Come back to the troubleshooting table and glossary when something goes wrong.

- [How a build works](#how-a-build-works)
- [Choose a toolchain](#choose-a-toolchain)
- [Setting up Visual Studio (MSVC)](#setting-up-visual-studio-msvc)
  - [Setup](#setup)
  - [Creating a project](#creating-a-project)
  - [Build and run](#build-and-run)
  - [Notes](#notes)
- [Installing g++/gcc on Windows](#installing-ggcc-on-windows)
  - [1. Install MSYS2](#1-install-msys2)
  - [2. Install the toolchain](#2-install-the-toolchain)
  - [3. Add the compilers to PATH](#3-add-the-compilers-to-path)
  - [4. Verify](#4-verify)
  - [Using g++ with CMake on Windows](#using-g-with-cmake-on-windows)
  - [Notes](#notes-1)
- [Your first project with CMake](#your-first-project-with-cmake)
  - [1. Check your tools](#1-check-your-tools)
  - [2. Project layout](#2-project-layout)
  - [3. src/main.cpp](#3-srcmaincpp)
  - [4. CMakeLists.txt](#4-cmakeliststxt)
  - [5. Build and run](#5-build-and-run)
  - [Other ways to start](#other-ways-to-start)
- [Calling C from C++](#calling-c-from-c)
  - [C header: mathutil.h](#c-header-mathutilh)
  - [C source: mathutil.c](#c-source-mathutilc)
  - [C++ caller: main.cpp](#c-caller-maincpp)
  - [CMake](#cmake)
  - [Notes](#notes-2)
- [Compiling a C file on its own](#compiling-a-c-file-on-its-own)
  - [Compile only, without linking](#compile-only-without-linking)
  - [Compile and link a C file that has main](#compile-and-link-a-c-file-that-has-main)
  - [Mixed C and C++ by hand (without CMake)](#mixed-c-and-c-by-hand-without-cmake)
  - [MSVC equivalents](#msvc-equivalents)
  - [Notes](#notes-3)
- [Troubleshooting quick reference](#troubleshooting-quick-reference)
- [Glossary](#glossary)

## How a build works

Turning source code into a program takes three steps: preprocess, compile, then link. Knowing them makes most error messages readable, because each error comes from one step.

1. **Preprocess.** Lines starting with `#`, such as `#include "mathutil.h"`, are handled first. `#include` pastes the header’s text into the source file, so every file that uses a function sees its declaration.
2. **Compile.** Each `.c` or `.cpp` file is compiled on its own into an object file (`.o` with gcc, `.obj` with MSVC). Object files hold machine code, but calls to functions in other files are left as unresolved names.
3. **Link.** The linker joins all object files and libraries into one executable and fills in those names. If a function was declared but never defined anywhere, the build fails here, not in step 2.

![Build pipeline: each file compiles on its own, then the linker joins them](images/build-pipeline.png)

The header is copied into both source files, each source file becomes its own object file, and only the linker sees them all together.

**Declarations and definitions.** A header usually holds declarations, such as `int add(int a, int b);`, which say a function exists. A source file holds the definition, the function’s body. Every file that calls a function needs its declaration, and exactly one file in the program supplies the definition.

**Where the build system fits.** For two files you can run the compiler by hand (see Compiling a C file on its own). For anything larger, a build system such as CMake works out which files to compile, with which flags, and in what order.

## Choose a toolchain

On Windows, start with Visual Studio: one installer gives you the compiler, debugger, CMake and an editor. A toolchain is the compiler, linker and related tools that work together, and you pick one per project.

| Platform | Toolchain | Compiler commands | Install | Good for |
| --- | --- | --- | --- | --- |
| Windows | Visual Studio (MSVC) | `cl` | See Setting up Visual Studio | Beginners on Windows, debugging, Windows apps |
| Windows | MSYS2 (MinGW-w64) | `gcc`, `g++` | See Installing g++/gcc on Windows | Following Linux-style tutorials, command-line work |
| Linux (Debian/Ubuntu) | GCC | `gcc`, `g++` | `sudo apt install build-essential cmake gdb` | Linux development |
| macOS | Apple Clang | `clang`, `clang++` (also answer to `gcc`, `g++`) | `xcode-select --install`, then `brew install cmake` | Mac development |

**Visual Studio is not Visual Studio Code.** Visual Studio is a full IDE that includes a compiler. VS Code is an editor with no compiler, so it needs one of the toolchains above installed separately, plus the C/C++ and CMake Tools extensions.

Your code is portable across toolchains as long as it sticks to standard C and C++. What is not portable is compiled output: object files and libraries built by MSVC cannot be linked with ones built by MinGW.

## Setting up Visual Studio (MSVC)

Visual Studio compiles both C and C++ with its MSVC compiler (`cl.exe`), which picks the language from the file extension: `.c` files are compiled as C and `.cpp` files as C++. They link together into one program, so the `extern "C"` guidance in Calling C from C++ applies unchanged.

### Setup

1. Download Visual Studio Community, the free edition, from [visualstudio.microsoft.com](https://visualstudio.microsoft.com).
2. In the installer, select the **Desktop development with C++** workload. Its defaults include the MSVC compiler, the debugger and **C++ CMake tools for Windows**, so you do not need to install CMake separately.
3. Finish the install and start Visual Studio.

### Creating a project

| Route | Steps |
| --- | --- |
| Visual Studio project | File → New → Project → **Console App** (C++). Add a C file with Add → New Item and give it the `.c` extension. |
| CMake project | File → Open → Folder, and open a folder containing a `CMakeLists.txt`. Visual Studio detects it and builds with that file. Starting from scratch, pick a CMake project template. |

### Build and run

- **Build:** Ctrl+Shift+B. Errors appear in the Error List and Output windows.
- **Run without the debugger:** Ctrl+F5. The console window stays open after the program ends, so you can read its output.
- **Run with the debugger:** F5. Set a breakpoint first by clicking in the left margin of a code line, or by pressing F9.
- **Command line:** open “Developer Command Prompt for VS” or “Developer PowerShell for VS” from the Start menu. An ordinary terminal does not know where `cl` is. For example, `cl /c mathutil.c` compiles without linking, like `gcc -c`.

### Notes

- **A `.c` file compiled as C++:** if C-only code produces errors, right-click the file → Properties → C/C++ → Advanced → **Compile As** → “Compile as C Code (/TC)”.
- **Precompiled headers:** Console App templates in Visual Studio 2019 and later do not use them. If your project has them turned on (older templates, or the Windows Desktop Wizard with “Precompiled Header” checked), a `.c` file cannot use the C++ precompiled header and fails with error C1853. Turn them off for that file: Properties → C/C++ → Precompiled Headers → Not Using Precompiled Headers.
- **C standard:** C11 and C17 need Visual Studio 2019 version 16.8 or later, selected under C/C++ → Language → C Language Standard (`/std:c11` or `/std:c17`). MSVC does not support variable-length arrays.
- **Flag style:** MSVC options start with `/` and gcc options with `-`. Compiling a C file on its own has a side-by-side table.

## Installing g++/gcc on Windows

On Windows, the usual way to get g++ and gcc is MSYS2, which installs the MinGW-w64 toolchain. Skip this section if you use Visual Studio’s MSVC compiler instead.

### 1. Install MSYS2

Download the installer from [msys2.org](https://www.msys2.org) and run it, keeping the default folder `C:\msys64`. Alternatively, in a terminal: `winget install MSYS2.MSYS2`.

### 2. Install the toolchain

Open the **MSYS2 UCRT64** terminal from the Start menu and update the package database. If it asks you to close the terminal, reopen it and run the command again.

```
pacman -Syu
```

Then install the compilers, debugger and build tools (gcc, g++, gdb, make). When pacman asks which members of the group to install, press Enter to accept all of them:

```
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```

Optionally install CMake and Ninja inside MSYS2 as well:

```
pacman -S mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja
```

### 3. Add the compilers to PATH

So that `g++` works from any terminal, not only the MSYS2 one:

1. Open Start and search for “Edit the system environment variables”.
2. Click **Environment Variables**, select **Path** under User variables, and click **Edit**.
3. Click **New** and enter `C:\msys64\ucrt64\bin`.
4. Click OK on every dialog, then open a new terminal.

### 4. Verify

```
g++ --version
gcc --version
gdb --version
```

Each command should print a version number. Then compile a test file:

```
g++ main.cpp -o main.exe
.\main.exe
```

### Using g++ with CMake on Windows

With the MinGW toolchain on PATH, tell CMake which generator to use:

```
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

Use `-G Ninja` if you installed Ninja. Always pass -G here: without it, CMake picks the Visual Studio generator whenever Visual Studio is installed, and the build ignores g++.

### Notes

- **Do not mix toolchains:** libraries built with MSVC and with MinGW are not binary compatible, so build everything for one project with one toolchain.
- **Command not found:** reopen the terminal after changing PATH, and check that `C:\msys64\ucrt64\bin` contains `g++.exe`.
- **`make` is called `mingw32-make`:** outside the MSYS2 terminal, the MinGW toolchain’s make program is `mingw32-make.exe`. Tutorials that say `make` mean this one. CMake’s “MinGW Makefiles” generator finds it by itself.
- **Running programs:** in PowerShell, run a program in the current folder as `.\main.exe`. In Command Prompt, `main.exe` is enough.
- **Other MSYS2 terminals:** MINGW64 and CLANG64 use different package prefixes, for example `mingw-w64-x86_64-toolchain`. UCRT64 is the current recommended environment.

## Your first project with CMake

This walkthrough builds a Hello World program with CMake, which works with every toolchain above. CMake does not compile anything itself: it reads `CMakeLists.txt` and generates build files for your toolchain, such as a Visual Studio solution or Makefiles.

### 1. Check your tools

Open a new terminal and run `cmake --version`, then your compiler’s version command: `g++ --version`, or `cl` in the Developer Command Prompt. If either is not found, go back to Choose a toolchain.

### 2. Project layout

```
myproject/
├── CMakeLists.txt
├── src/
│   └── main.cpp
└── build/          (created by the build step)
```

Keep source files in `src/`. The `build/` folder holds only generated files, so it is safe to delete and should stay out of version control.

### 3. `src/main.cpp`

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world!\n";
    return 0;
}
```

### 4. `CMakeLists.txt`

```cmake
# Oldest CMake version this file supports
cmake_minimum_required(VERSION 3.21)

# Project name and its languages (CXX means C++)
project(myproject LANGUAGES CXX)

# Compile as C++20, and stop if the compiler cannot
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Build a program called myproject from these source files
add_executable(myproject src/main.cpp)
```

For plain C, use `LANGUAGES C`, name the file `main.c`, and set `CMAKE_C_STANDARD 17`.

### 5. Build and run

Run these from the `myproject` folder:

```
cmake -S . -B build      # configure: read CMakeLists.txt, write build files into build/
cmake --build build      # build: compile and link
```

With MSYS2 g++, add `-G "MinGW Makefiles"` (or `-G Ninja`) to the configure command. Where the program lands depends on the generator:

| Generator | Run the program |
| --- | --- |
| Makefiles or Ninja (Linux, macOS, MSYS2) | `./build/myproject` (PowerShell: `.\build\myproject.exe`) |
| Visual Studio (the default on Windows when Visual Studio is installed) | `.\build\Debug\myproject.exe` |

After editing code, run only `cmake --build build` again. CMake reruns the configure step by itself when `CMakeLists.txt` changes.

**In Visual Studio:** File → Open → Folder on `myproject` runs the configure and build steps for you. Choose `myproject.exe` as the startup item in the toolbar, then press Ctrl+F5.

### Other ways to start

- **IDE templates:** Visual Studio, CLion, Xcode and Qt Creator generate a project from a wizard (File → New Project). CLion and VS Code (with the CMake Tools extension) open CMake projects directly.
- **Single file:** for a quick test, `g++ main.cpp -o main` or `gcc main.c -o main` needs no project setup.
- **Other build systems:** Make, Meson and Bazel also work, but CMake is the safest default.
- **Dependencies:** add libraries with vcpkg or Conan, or with CMake’s `FetchContent`.

## Calling C from C++

C++ can call C code, but the C++ compiler must be told that the C functions use C linkage. C++ mangles function names to support overloading and C does not, so without that hint the linker looks for a mangled name that does not exist and reports an “undefined reference” error.

`extern "C"` tells the C++ compiler to use C’s naming rules for those functions, so it looks for the plain name `add` that the C compiler produced. The example below has three files in `src/`:

```
myproject/
├── CMakeLists.txt
└── src/
    ├── main.cpp      C++: calls add()
    ├── mathutil.h    declares add(), shared by both languages
    └── mathutil.c    C: defines add()
```

### C header: `mathutil.h`

```c
#ifndef MATHUTIL_H
#define MATHUTIL_H

#ifdef __cplusplus
extern "C" {
#endif

int add(int a, int b);

#ifdef __cplusplus
}
#endif

#endif
```

The `#ifdef __cplusplus` guards let one header compile as C (where `extern "C"` is not valid) and as C++.

### C source: `mathutil.c`

```c
#include "mathutil.h"

int add(int a, int b) {
    return a + b;
}
```

### C++ caller: `main.cpp`

```cpp
#include <iostream>
#include "mathutil.h"

int main() {
    std::cout << add(2, 3) << "\n";
}
```

### CMake

```cmake
cmake_minimum_required(VERSION 3.21)
project(myproject LANGUAGES C CXX)

add_executable(myproject src/main.cpp src/mathutil.c)
```

`LANGUAGES C CXX` makes CMake compile `.c` files with the C compiler and `.cpp` files with the C++ compiler, then link them together.

### Notes

- **Third-party C headers:** most already have the `__cplusplus` guards. If one does not, wrap the include yourself:

  ```cpp
  extern "C" {
  #include "legacy.h"
  }
  ```
- **Name C files `.c`, not `.cpp`:** a `.c` file is compiled as C. Renaming it to `.cpp` compiles it as C++, and C-only code may break.
- **What can cross the boundary:** an `extern "C"` function’s declaration can use only types C understands: built-in types, pointers, plain structs and enums. Classes, templates, references and overloads cannot appear in it.
- **Exceptions:** a C++ exception must not escape into C code. Catch it inside any C++ function that C calls, and return an error code instead.
- **C calling C++:** write `extern "C"` wrapper functions in a `.cpp` file. C cannot use C++ names or classes directly.

## Compiling a C file on its own

A C file can be compiled by itself even when it includes a header with `extern "C"` guards. The C compiler does not define `__cplusplus`, so the preprocessor skips the `extern "C" { ... }` lines and only the plain C declarations remain.

### Compile only, without linking

```
gcc -c src/mathutil.c -o mathutil.o
```

The `-c` flag stops after compilation and produces an object file. Use it for a file with no `main`, like `mathutil.c`.

### Compile and link a C file that has `main`

```
gcc src/main.c src/mathutil.c -o myapp
```

### Mixed C and C++ by hand (without CMake)

```
gcc -c src/mathutil.c -o mathutil.o
g++ -c src/main.cpp -o main.o
g++ main.o mathutil.o -o myapp
```

Link with `g++`, not `gcc`, so the C++ standard library is included.

### MSVC equivalents

| Task | g++/gcc | MSVC (`cl`) |
| --- | --- | --- |
| Compile only | `gcc -c mathutil.c` | `cl /c mathutil.c` |
| Compile and link | `gcc main.c mathutil.c -o myapp` | `cl main.c mathutil.c /Fe:myapp.exe` |
| Add header folder | `-I path/to/headers` | `/I path\to\headers` |

### Notes

- **No `main`:** `gcc mathutil.c -o out` fails at the link step with “undefined reference to `main`” (MinGW may say `WinMain`; MSVC says `LNK1561: entry point must be defined`). Use `-c` or `/c`, or add the file to a program that has a `main`.
- **Header location:** if the header is not next to the `.c` file, add `-I path/to/headers` (or `/I` for `cl`) so the preprocessor can find it.
- **In CMake:** list the `.c` file in `add_executable`, or build it separately with `add_library(mathutil STATIC src/mathutil.c)` and link it with `target_link_libraries(myproject PRIVATE mathutil)`.

## Troubleshooting quick reference

| Error or symptom | Build step | Likely cause | Fix |
| --- | --- | --- | --- |
| `undefined reference to 'add'` (gcc) or `LNK2019: unresolved external symbol` (MSVC) when C++ calls C | Link | The header lacks `extern "C"` guards | Add the `#ifdef __cplusplus` guards, or wrap the `#include` in `extern "C" { }` |
| The same error for any function | Link | The file that defines the function is not in the build | Add that `.c` or `.cpp` file to `add_executable` or to the compile command |
| `undefined reference to main` or `WinMain` (gcc) or `LNK1561` (MSVC) | Link | Linking a file that has no `main` | Compile with `-c` (or `/c`), or add a file with `main` |
| `No such file or directory` (gcc) or `C1083: Cannot open include file` (MSVC) on an `#include` | Preprocess | The header is outside the include path | Add `-I` (gcc) or `/I` (cl), or `target_include_directories` in CMake |
| `g++` or `cl` is not recognized | Setup | The compiler is not on PATH | MSYS2: add `C:\msys64\ucrt64\bin` to PATH and open a new terminal. MSVC: use the Developer Command Prompt |
| C-only code fails in a `.c` file in Visual Studio | Compile | The file is compiled as C++ | Set Compile As to “Compile as C Code (/TC)” in the file’s properties |
| `C1853` precompiled header error in a `.c` file | Compile | A C++ precompiled header cannot be used from C | Set Precompiled Headers to “Not Using” for that file |
| Link errors mixing MSVC and MinGW libraries | Link | The two toolchains are not binary compatible | Build the whole project with one toolchain |
| CMake uses MSVC when you wanted g++ | Configure | Visual Studio is the default generator when installed | Pass `-G "MinGW Makefiles"` or `-G Ninja`, in a fresh `build` folder |
| Program file not found after building | Run | The generator put it in a different folder | Check `build\Debug\` (Visual Studio generator) or `build\` (others) |
| Console window closes before you can read output | Run | Started with F5 and the program ended | Run with Ctrl+F5, or set a breakpoint on the last line |

## Glossary

| Term | Meaning |
| --- | --- |
| Build system | A tool that decides what to compile and link, and in what order. CMake, Make, Meson and MSBuild are examples. |
| CMake generator | The kind of build files CMake writes: Visual Studio solutions, Makefiles or Ninja files. Chosen with `-G`. |
| Compiler | Turns one source file into an object file. Examples: `gcc` (C), `g++` (C++), `cl` (MSVC, both). |
| Declaration | Says a function or variable exists and gives its type, such as `int add(int a, int b);`. Usually in a header. |
| Definition | The actual body of a function, or the storage for a variable. Exactly one per program. |
| Executable | The finished program: `myapp.exe` on Windows, `myapp` on Linux and macOS. |
| `extern "C"` | Tells a C++ compiler to use C naming rules for a function, so C and C++ code can call each other. |
| Header (`.h`, `.hpp`) | A file of declarations that other files pull in with `#include`. |
| IDE | Integrated development environment: an editor, build and debugger in one app, such as Visual Studio or CLion. |
| Include path | The folders the preprocessor searches for headers. Extended with `-I`, `/I` or `target_include_directories`. |
| Linker | Joins object files and libraries into an executable and connects calls to their definitions. |
| Library | Precompiled code you link into a program: static (`.a`, `.lib`) or dynamic (`.so`, `.dylib`, `.dll`). |
| Name mangling | How C++ encodes argument types into function names so overloads can coexist. C does not mangle names. |
| Object file (`.o`, `.obj`) | Compiled machine code for one source file, not yet a program. |
| Preprocessor | Handles `#include`, `#define` and `#ifdef` before compiling. |
| Toolchain | A compiler, linker and related tools that work together, such as MSVC or MinGW-w64. |
