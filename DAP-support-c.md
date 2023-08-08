Create a `.solution` file in your working directory. Then pass the `-g` parameter to the compiler like this

```
[HELLO WORLD]
entry_point="/path/to/my/entry_point_file/main.c"
output="/path/where/the/program/will/be/written/hello_world"
parameters="-g"
```

That will tell the compiler to compile in debug mode.

## How to setup DAP to debug with C
Please note that this section has nothing to do with [compiler.nvim](https://github.com/Zeioth/compiler.nvim). I'm documenting this to make your life easier. To debug C with DAP you have to:

* Install the package `lldb` in your system
* [Setup `DAP` for C](https://github.com/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation#ccrust-via-lldb-vscode)

Here you have an example of how to configure DAP for C

```lua
local dap = require("dap")

-- C
dap.adapters.lldb = {
  type = 'executable',
  command = '/usr/bin/lldb-vscode', -- path of your netcoredbg executable
  name = 'lldb'
}
dap.configurations.c = {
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
  },
}
```

## How to check if everything works
Compile your program with `Build solution`, add a break point to your code, and then run `DAP`. You will see something like this.

![screenshot_2023-08-08_02-45-21_084814406](https://github.com/Zeioth/compiler.nvim/assets/3357792/0bf3d722-5fdf-45d2-ae02-3444a2f78543)