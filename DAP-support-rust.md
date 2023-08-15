In order to debug your programs, you have to compile them in debug mode as described next

## Compiling Rust in debug mode
Create a `.solution.toml` file in your working directory. Then pass the `-g` argument to the compiler like this

```toml
[HelloWorld]
entry_point = "/path/to/my/entry_point_file/main.rs"
output = "/path/where/the/program/will/be/written/hello_world"
arguments = "-g"
```

That will tell the compiler to compile in debug mode.

## How to setup DAP to debug with Rust
Please note that this section has nothing to do with [compiler.nvim](https://github.com/Zeioth/compiler.nvim). I'm documenting this to make your life easier. To debug Rust with DAP you have to:

* Install the `codelldb` adapter using `mason-dap`.
* [Setup `DAP` for rust](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#ccrust-via-lldb-vscode)

Here you have an example of how to configure DAP for rust

```lua
local dap = require("dap")

-- Rust
dap.adapters.codelldb = {
  type = 'server',
  port = "${port}",
  executable = {
    command = vim.fn.stdpath('data')..'/mason/bin/codelldb',
    args = {"--port", "${port}"},
    detached = function() if vim.fn.has('win32') == 1 then return false else return true end end,
  }
}
dap.configurations.rust = {
  {
    name = 'Launch',
    type = 'lldb',
    request = 'launch',
    program = function() -- Ask the user what executable wants to debug
      return vim.fn.input('Path to executable: ', vim.fn.getcwd() .. '/bin/program', 'file')
    end,
    cwd = '${workspaceFolder}',
    stopOnEntry = false,
    args = {},
    initCommands = function() -- add rust types support
      -- Find out where to look for the pretty printer Python module
      local rustc_sysroot = vim.fn.trim(vim.fn.system('rustc --print sysroot'))

      local script_import = 'command script import "' .. rustc_sysroot .. '/lib/rustlib/etc/lldb_lookup.py"'
      local commands_file = rustc_sysroot .. '/lib/rustlib/etc/lldb_commands'

      local commands = {}
      local file = io.open(commands_file, 'r')
      if file then
        for line in file:lines() do
    table.insert(commands, line)
        end
        file:close()
      end
      table.insert(commands, 1, script_import)

      return commands
    end,
  }
}
```

## How to check if everything works
Compile your program with `Build solution`, add a break point to your code, and then run `DAP`. You will see something like this.

![screenshot_2023-08-08_02-33-14_125206035](https://github.com/Zeioth/compiler.nvim/assets/3357792/621b16ac-a577-43f3-b5b7-876cc8765e89)

Congratulations, now you can compile and debug Rust.

## Important for you to know
* Note that mason installs the debugger for you. You don't need to install any system dependency.
* If you find any issue while configuring DAP, run `:DapSetLogLevel trace` and `:DapShowLog` to find the reason.
* **Update 11/08/2023:** Passing `arguments` in a `.solution.toml` file is not required anymore, as by default [Compiler.nvim](https://github.com/Zeioth/compiler.nvim) now passes the `-g` argument to the rust compiler (`rustc`) to enable debug mode. But if you create a `.solution.toml` file in your project you will still have to set the argument manually, as that will overwrite the default compiler arguments with your own.
* **Update 15/08/20223:** If you use the new options `Cargo build and run` or `Cargo build`, then you must enable debug mode in your `Cargo.toml` [this way](https://stackoverflow.com/questions/38803760/how-to-get-a-release-build-with-debugging-information-when-using-cargo).