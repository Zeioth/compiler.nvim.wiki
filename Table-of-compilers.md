These are the compilers that we used to compile every language. It is important to know this in case you want to pass parameters to the compiler in your `.solution` file.

| Language | Compiler |
|--|--|
| c | `gcc` |
| c++ | `g++` |
| c# | `csc` |
| java | `javac` |
| rust | `rustc` |
| python | `python` (interpreted), `nuitka` (machine code), `pyinstaller` (bytecode) |
| ruby | `ruby` (interpreted/bytecode), `rubyc` gem (machine code) |
| asm x86-64 | `asm` to compile and `mingw-w64` for the linker `ld` |
| shell | `sh` |
| make | `make` |


If you want to use a different compiler, you can fork the project and edit your language in `/compiler/languages/` or creating a `Makefile`.

If you are on linux/WLS, you can install all the dependencies for compiler.nvim with the next command:

`Work in progress`

If you are on windows without WLS, then you will have to manually install the required compilers, which don't advise, as it can be quite tricky.