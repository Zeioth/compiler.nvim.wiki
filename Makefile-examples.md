In this section I'm gonna cover how to do use [compiler.nvim](https://github.com/Zeioth/Compiler.nvim) to run custom commands.

## Hello world
Create a Makefile in your working directory and copy/paste this:
```makefile
all: hello

hello:
  echo "Hello, World"
```
When you open the compiler you will see the option to run it
![screenshot_2023-10-31_00-55-16_370533289](https://github.com/Zeioth/compiler.nvim/assets/3357792/5c631e0d-3e2a-4282-9791-9d1313f29fa4)

And this is the result
![screenshot_2023-10-31_00-55-22_742539119](https://github.com/Zeioth/compiler.nvim/assets/3357792/d5e9faad-579a-44e7-9054-6188f58dc2a1)

In the same way you can run hello world, you can execute any command necessary to build your program.

## Supported build automation tools
If you have any of the next files in your current working directory, they will be displayed in [Compiler.nvim](https://github.com/Zeioth/compiler.nvim):

* `./Makefile`
* `./CmakeLists.txt`