When [compiler.nvim](https://github.com/Zeioth/Compiler.nvim) detects a `mason.build` file in the current working directory, Telescope will be populated with all its `executable` and `custom_target` entries.

## Hello world
Create a meson.build file in your working directory and copy/paste this:
```meson
project('HelloWorld', 'cpp')

# Example of a target
hello_world = executable('hello_world', 'main.cpp')

# Example of custom target to run all tasks
build_all_target = custom_target('build_all', command: 'echo', output: 'echo', input: [hello_world])
```

Now let's create the file we are building on the example above: Create `main.cpp` in the same directory.
```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

When you open the compiler you will see the option to run it
![screenshot_2024-03-23_04-05-25_431130767](https://github.com/Zeioth/compiler.nvim/assets/3357792/e2a61fbb-470c-4185-9d36-4608acf664cc)

And this is the result
![screenshot_2024-03-23_04-05-32_973303881](https://github.com/Zeioth/compiler.nvim/assets/3357792/7d9efbe1-da2e-4eef-9844-b19216468009)

In the same way you can run hello world, you can execute any command necessary to build your program.

## More info
(optionally) You can define the next globals

| global | defaut value |
|--|--|
| `MESON_CLEAN_FIRST` | false |
| `MESON_BUILD_ROOT` | ./build |
| `MESON_BUILD_TYPE` | "debug" |

Example:
> let g:MESON_BUILD_TYPE='Release'

Globals persist between Neovim sessions.