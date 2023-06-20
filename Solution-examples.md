In this section I'm gonna cover how to do use [compiler.nvim](https://github.com/Zeioth/Compiler.nvim) to create a solution. Using a solution you can define the `entry_point` and `output` of the program(s) of your project. You can optionally define the `parameters` to pass to the compiler, and an `executable` to run after the compilation ends.

## Setting the entry point and output of your program(s)
Create a `.solution` file in your working directory by using this template:

```
[HELLO WORLD]
entry_point = "/path/to/my/entry_point_file/main.c"
output = "/path/where/the/program/will/be/written/hello_world"
parameters = ""

[SOLUTION]
executable = "/program/to/execute/after/the/solution/has/compiled/this_is_my_program"
```

Where every [entry] represents a program to compile

| option | Description |
|--|--|
| [entry] | Anything inside the brackets will be ignored. Write anything you want inside. You can use it to easily identify your program.  |
| entry_point | Path of the file containint the entry point of the program.  | 
| output | Path where the compiled program will be written. | 
| parameters | Are optional parameters to pass to the compiler. If you don't need them you can delete this option or leave it as emtpy string if you want. | 

[SOLUTION] represents the executable to run after all programs in the solution have compiled. This section is optional and can be deleted safely.

| Option | Description |
|--|--|
| [SOLUTION] | Anything inside the brackets will be ignored. But keeping the the default name [SOLUTION] is recommended. |
| executable | Path to a program to execute after the compilation finishes. | 

Please, respect the syntax of the config file, as we intentionally do not parse errors in order to keep the compiler code simple.

## Advanced example
Here we are doing the same, but our solution compile multiple programs in parallel. One of them passes parameters to the compiler. Also the solution won't be executed afterwards, as it doesn't include the special section `[SOLUTION]` to specify the `executable` (see previous example).
```
[HELLO WORLD]
entry_point = "/path/to/my/entry_point_file/main.c"
output = "/path/where/the/program/will/be/written/hello_world"
parameters = "-Wall"

[HELLO CHURRO]
entry_point = "/path/to/my/entry_point_file/main.c"
output = "/path/where/the/program/will/be/written/hello_world"
parameters = "-Wall"
```