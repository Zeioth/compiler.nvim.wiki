As you probably know, [compiler.nvim](https://github.com/Zeioth/compiler.nvim) is just a user interface that calls the right compiler depending the filetype of the buffer you are editing. This means you will need to have the actual compiler installed on your system to be able to compile. These are the compilers we use to compile every language:

| Language | Compiler |
|--|--|
| c | `gcc` |
| c++ | `g++` |
| c# | `csc` |
| java | `javac` |
| rust | `rustc` |
| python | `python` (interpreted), `nuitka` (machine code), `pyinstaller` (bytecode) |
| ruby | `ruby` |
| asm x86-64 | `asm` to compile and `mingw-w64` to call the linker `ld` |
| shell | `sh` |
| make | `make` |


If you want to use a different compiler, you can fork the project and edit your language in `/compiler/languages/` or creating a `Makefile`.

## How to install the dependencies

If you are on linux/WLS, you can install all the dependencies for [compiler.nvim](https://github.com/Zeioth/compiler.nvim) with the next command:

### arch linux
```sh
# This is WIP, only for arch linux. Please be patient.
# During the next days I'll write them for ubuntu/WSL/arch.

# Only on the AUR → pyinstaller
paru -Syu mingw-w64 mono jdk-openjdk rust nasm nuitka pyinstaller python ruby make
```

### Ubuntu / WSL
```sh
sudo apt update && sudo apt install mingw-w64 mono-complete default-jdk nasm rustc python ruby make &&
pip install pyinstaller &&
pip install pyinstaller &&
```

If you are on windows but don't want to use WLS, then you will have to manually install the required compilers, which I don't advise, as it can be unnecessarily difficult.