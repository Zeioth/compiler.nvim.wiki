F# is limited in comparison with other languages. `dotnet` won't let you compile unless you have a `.fsproj` in the current working directory.

## Run this file (interpreted)
This option will open the interactive F# REPL for the current file.

## Dotnet build and run
Compile and run your the project `.fsproj` file on the terminal.

## Dotnet run
Run the previously compiled F# program on the terminal.

## Considerations
As you can see we don't offer the usual compilation options `build & run`, `build`, `run`, and `build solution` for F#. They can't be implemented because `dotnet` is extremely closed in how it works. [This might change in the future](https://github.com/dotnet/designs/pull/296).