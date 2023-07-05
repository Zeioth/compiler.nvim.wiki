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
| assembly | `asm` & `mingw-w64` |
| make | make |

If you are on linux, or the windows linux subsystem, you can install all the compilers required by compiler.nvim with the next command:

`Work in progress`

If you want to use a different compiler, you can fork the project and edit your language in `/compiler/languages/` or creating a `Makefile`.