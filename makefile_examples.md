## Using the Makefile to call cmake
In this advanced example, we are are creating a `Makefile` in our working directory

``` makefile
all: run_cmake

run_cmake:
  cmake -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=1 -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake . -GNinja
```

This way we can compile using cmake, or any other bilding tool using `Run Makefile`. In fact using a Makefile you can run anything you want, including terminal commands.

![screenshot_2023-06-20_18-22-36_209521395](https://github.com/Zeioth/Compiler.nvim/assets/3357792/20f1a524-7e2f-4ef6-97f6-34749921266f)
