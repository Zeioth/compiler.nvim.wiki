Ruby is treated the same way we treat the other compilers. With one big particularity. Ruby can be:

* Interpreted
* Compiled to machine code
* Compiled to bytecode

In this section I will describe how we do it internally.

## Interpreted
This is how you would normally run a ruby program:

    # Internally we do
    ruby main.rb

## Compiled to machine code
We use ruby to compile the program to machine code. What  does, is to convert your code to C and compile it. This means your program can run even if the computer doesn't have a ruby interpreter. This way of compiling offers the maximum performance.

    # Internally we do
    rubyc main.rb

The way of running the resulting program is just

    ./program

## Compiled to bytecode
We use the tool `ruby dump` to convert the program to bytecode. This means your program can run in any machine that has the  interpreter, with a performance close to machine code. This way of compiling offers a portability as good as interpreted ruby, with a performance close to machine code. (similar to a java/C# program).

    # Internally we do
    ruby --dump=insns main.rb > ./bin/program

Again, the way of running the resulting program is just:

    ruby ./bin/program

## Misc. considerations
Note that if you pass parameters in your `.solution` file, you are targeting only one type of compilation (as every type of compilation use a different compiler). If you want to do crazy stuff like performing all types of compilation at the same time, fork the project and write your own ruby backend.