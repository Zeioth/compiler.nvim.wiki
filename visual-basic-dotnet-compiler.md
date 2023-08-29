You MUST have a `.vsproj` project file in your current working directory in order for the visual basic dotnet compiler to work correctly. The available options for the visual basic dotnet compiler are


* `Dotnet build and run`
* `Dotnet build`

![screenshot_2023-08-29_15-19-24_044812481](https://github.com/Zeioth/compiler.nvim/assets/3357792/2e4084dd-ddd6-4057-9ece-d149ce068058)

## Considerations
As you can see we don't offer the usual compilation options `build & run`, `build`, `run`, and `build solution` for visual basic dotnet. They can't be implemented because `dotnet` is extremely privative in how they let their users compile. [This might change in the future](https://github.com/cartermp/designs/blob/a27fd42a68370f315bc2293dc748145f4075697f/proposed/simple-csharp-programs.md).

In the meantime use `.vbproj` files instead of `.solution.toml` files in your visual basic dotnet projects.