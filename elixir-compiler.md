It order to use [Compiler.nvim](https://github.com/Zeioth/compiler.nvim) with elixir, you must initialize your project directory with `mix proj-name`.


![screenshot_2023-10-04_19-22-38_175228509](https://github.com/Zeioth/compiler.nvim/assets/3357792/585c7c96-c378-449c-91df-f7492840be83)

Then you will be able to use it

![screenshot_2023-10-04_19-31-16_886148270](https://github.com/Zeioth/compiler.nvim/assets/3357792/40626278-e478-4127-88a9-defc9df927f4)

Example of using `Run REPL`:

![screenshot_2023-10-04_19-27-28_744174013](https://github.com/Zeioth/compiler.nvim/assets/3357792/4b6f4463-5adb-414b-9a7d-56be9f16cfec)

## Considerations
* `Mix run` require you to `:cd` your elixir project root dir before using it.
* `Run this file` can only run single file scripts and it can't resolve dependencies. But you don't need to create a mix project to use it. So use it as scratchpad along with `Run REPL`.
* Don't hesitate to open the terminal to use the other mix commands when you need them.