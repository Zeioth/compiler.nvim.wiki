You MUST have a `.fsproj` project file in your current working directory in order for the F# dotnet compiler to work correctly. The available options for the F# compiler are

## Run this file (interpreted)
This option will open the interactive F# REPL for the current file.

## Dotnet build and run
Compile and run your the project `.fsproj` file on the terminal.

## Dotnet run
Run the previously compiled F# program on the terminal.

## Considerations
As you can see we don't offer the usual compilation options `build & run`, `build`, `run`, and `build solution` for F#. They can't be implemented because `dotnet` is extremely privative in how they allow their users to compile. [This might change in the future](https://github.com/cartermp/designs/blob/a27fd42a68370f315bc2293dc748145f4075697f/proposed/simple-csharp-programs.md).