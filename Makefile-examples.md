In this section I'm gonna cover how to do use [compiler.nvim](https://github.com/Zeioth/Compiler.nvim) to run custom commands.

## Hello world
Create a Makefile in your working directory and copy/paste this:
```makefile
all: hello

hello:
  echo "Hello, World"
```
When you open the compiler you will see the option to run it
![screenshot_2023-10-30_21-02-23_535709798](https://github.com/Zeioth/compiler.nvim/assets/3357792/ca9bbbc8-2d15-4558-af1c-8c36b48e775d)


And this is the result
![screenshot_2023-10-30_21-45-14_720764086](https://github.com/Zeioth/compiler.nvim/assets/3357792/aaa7ca17-bc3f-4cce-a507-f4580dc06b0f)


In the same way you can run hello world, you can execute any command necessary to build your program.

## Support for other build automation tools
In the same way, if you have any of the next files in your current working directory, they will be displayed in [Compiler.nvim](https://github.com/Zeioth/compiler.nvim):

> This feature is currently work in progress, please come back later.