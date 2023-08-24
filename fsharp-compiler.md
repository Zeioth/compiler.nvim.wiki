You MUST have a `.fsproj` project file in your current working directory in order for the F# compiler to work correctly. The available options for the F# compiler are

* `Dotnet run this file on REPL`
* `Dotnet build and run`
* `Dotnet build`

![screenshot_2023-08-24_08-15-42_453035885](https://github.com/Zeioth/compiler.nvim/assets/3357792/b0d874a9-434e-409a-9c79-689214f96c35)

Example of using `Dotnet run this file on REPL`:

![screenshot_2023-08-24_08-23-00_656700441](https://github.com/Zeioth/compiler.nvim/assets/3357792/484aa9ab-9564-4837-9500-0a5be648374a)


## Considerations
As you can see we don't offer the usual compilation options `build & run`, `build`, `run`, and `build solution` for F#. They can't be implemented because `dotnet` is extremely privative in how they let their users compile. [This might change in the future](https://github.com/cartermp/designs/blob/a27fd42a68370f315bc2293dc748145f4075697f/proposed/simple-csharp-programs.md).

In the meantime use `.fsproj` files instead of `.solution.toml` files in your F# projects.