In this section I'm gonna cover how to do use [compiler.nvim](https://github.com/Zeioth/Compiler.nvim) to run custom commands.

## Hello world
Create a Makefile in your working directory and copy/paste this:
```makefile
all: hello

hello:
  echo "Hello, World"
```
When you open the compiler you will see the option to run it
![screenshot_2023-06-20_18-22-36_209521395](https://github.com/Zeioth/Compiler.nvim/assets/3357792/20f1a524-7e2f-4ef6-97f6-34749921266f)

And this is the result
![screenshot_2023-06-20_18-27-21_842079606](https://github.com/Zeioth/Compiler.nvim/assets/3357792/c6f44f36-f3bf-485a-b493-9ecb2a7d9f4e)

In the same way you can run hello world, you can execute any command necessary to build your program.

## Example 2 - Makefiles with more than one command
In this case we want to be able to run more than one command from our `Makefile`

``` makefile
all: hello

hello:
  echo "Hello, World"

other_command:
  <mycode>
```

We do it by using the neovim command `:make other_command`. As this is not directly supported by [compiler.nvim](https://github.com/Zeioth/compiler.nvim). Alternatively, you can use [makeit.nvim](https://github.com/Zeioth/makeit.nvim/blob/main/README.md).

## Building systems support
**Let me be clear**: [Compiler.nvim](https://github.com/Zeioth/compiler.nvim) do **NOT** support building systems.

If you need to use a building system like `cmake` or `maven`, then you must run them from the terminal, or using another neovim plugin specifically designed for this purpose. Which at the moment of writing this lines, do not exist yet.

**Update 15/08/2023:** We now support the building systems `dotnet build` for `C#`, `cargo build` for `rust` and `go build` for `go`. This has been possible because these systems provide a deterministic way to run the executable they compile, which is not the case for `cmake` and `maven`.