As you probably know, [compiler.nvim](https://github.com/Zeioth/compiler.nvim) is just a user interface that calls the right compiler depending the filetype of the buffer you are editing. This means you will need to have the actual compiler installed on your system to be able to compile. These are the compilers we use to compile every language:

| Language | Compiler |
|--|--|
| c | `gcc` |
| c++ | `g++` |
| c# | `csc` |
| java | `javac` |
| rust | `rustc` |
| go | `go build` |
| python | `python` (interpreted), `nuitka` (machine code), `pyinstaller` (bytecode) |
| ruby | `ruby` |
| lua | `lua` |
| perl | `perl` |
| asm x86-64 | `nasm` to compile and `mingw-w64` to call the linker `ld` |
| shell | `sh` |
| make | `make` |

This information is important so you can pass parameters to the compiler using a `.solution` file, if you decide to do so.

If you want to use a different compiler, you can fork the project and edit your language in `/compiler/languages/` or creating a `Makefile`.