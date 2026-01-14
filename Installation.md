# Installation

This page explains how to build the Weather Data Analysis System from source.

Prerequisites
- GCC (or another C compiler supporting C99)
- make
- git
- (Optional) Python 3 for auxiliary scripts
- (Optional) On Windows: MSYS2 / MinGW or Visual Studio (adjust commands accordingly)

Clone the repository
```bash
git clone https://github.com/Arintakdas/Weather-Data-Analysis-System.git
cd Weather-Data-Analysis-System
```

Build (Linux / macOS)
```bash
# If a Makefile is present
make

# Or compile manually
gcc -o weather_main src/main.c src/parser.c src/analysis.c src/utils.c -Iinclude -lm
```
Build (Windows)
- Using MinGW/MSYS2:
```bash
gcc -o weather_main.exe src\main.c src\parser.c src\analysis.c src\utils.c -Iinclude -lm
```
- Using Visual Studio: create a new C console project and add the .c/.h files or use `cl` with appropriate include flags.

Where the executable will be
- After build, the executable `weather_main` (or `weather_main.exe`) will be in the repository root or `bin/` directory depending on the Makefile configuration.

Common build issues
- Missing headers: ensure `include/` is in the include path.
- Linker errors for math functions: add `-lm`.
- If make fails, inspect the Makefile for platform-specific flags.

Next: see [Usage](Usage.md) for running the program with example datasets.