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


## Advanced example 1
In this advanced example, we are are creating a `Makefile` in our working directory to build a project that uses cmake to build and/or run.

``` makefile
all: run_cmake

run_cmake:
  cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=1 -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake . -GNinja
```

As you can see by leveraging Makefile, we can tell `Run Makefile` to run anything we want.

## Advanced example 2
In this case we also have an external building system, but this time we have several commands we would like to call

``` makefile
all: run_cmake

run_cmake:
  cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=1 -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake . -GNinja

other_command:
  some_other_command
```

To do so, we use the command `:make other_command`


## ⭐ Contribute with your examples ⭐
If you have examples for clang, maven, or any other building tool, please, open an issue. I will write your examples here.