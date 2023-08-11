By default [compiler.nvim](https://github.com/Zeioth/compiler.nvim) compile your programs in debug mode. You don't need to do anything special to debug them with `DAP`.

But there are 3 important thing for you to know:

* `Build & run`, and `Build` compile in debug mode by default.
* But if you create a `.solution` file in your project, that will overwrite the default compiler arguments with your own. So if you want to compile in debug mode in that scenario, you will have to manually pass the argument (as explained in every language section here).
* If you want to compile in production mode, create a `.solution` file and set your own `arguments`. This will overwrite the default compiler `arguments` with your own values. For more details see [solution](https://github.com/Zeioth/Compiler.nvim/wiki/solution-examples).


Here you can find details about how configure DAP for every language:

* [c](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-c)
* [c++](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-cpp)
* [c#](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-C%23)
* [java](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-java)
* [python](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-python)
* [lua](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-lua)
* [rust](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-rust)
* [go](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-go)
* [shell](https://github.com/Zeioth/compiler.nvim/wiki/DAP-support-shell)

I recommend you to check the [DAP official docs](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation) too.