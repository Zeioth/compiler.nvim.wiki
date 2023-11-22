In this section I describe in which situation you should use every option of the compiler.

## Basic usage
`Build and run program`, `Build program` and `Run program` are meant to be used when you are just testing the compiler, or creating your own project. It uses the default entry_point and output specified by the code conventions of your current filetype.

## Solution usage
`Build solution` Is the option you use to tell [Compiler.nvim](https://github.com/Zeioth/compiler.nvim) the `entry_point` and `output` of one or more of your programs in the current working directory. You do it creating a `.solution.toml` file in your working directory. You can do it [this way](https://github.com/Zeioth/compiler.nvim#creating-a-solution-optional).

## Build automation utilities usage
Instead of using a `.solution.toml` file, you might prefer to use `make`, `cmake`, `gradle` or any other build automation utility to compile and run your code. You can do it [this way](https://github.com/Zeioth/compiler.nvim#build-automation-utilities-optional).