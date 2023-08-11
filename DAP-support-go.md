Nothing special needs to be done for Go.

## How to setup DAP to debug with Go
Please note that this section has nothing to do with [compiler.nvim](https://github.com/Zeioth/compiler.nvim). I'm documenting this to make your life easier. To debug Go with DAP you have to:

* Have the system dependency `dlv`.
* Have initialized your module with `go mod init module_name`.
* `:cd` your project before running DAP.

Here you have an example of how to configure DAP for go

```lua
local dap = require("dap")

-- Go
-- Requires:
-- * You have the system dependency 'dlv'.
-- * You have initialized your module with 'go mod init module_name'.
-- * You :cd your project before running DAP.
-- note that no mason package or nvim plugin is required.
dap.adapters.delve = {
  type = 'server',
  port = '${port}',
  executable = {
    command = '/usr/bin/dlv', -- Ensure this is correct
    args = {'dap', '-l', '127.0.0.1:${port}'},
  }
}
dap.configurations.go = {
  {
    type = "delve",
    name = "Compile module and debug this file",
    request = "launch",
    program = "./${relativeFileDirname}",
  },
  {
    type = "delve",
    name = "Compile module and debug this file (test)",
    request = "launch",
    mode = "test",
    program = "./${relativeFileDirname}"
  },
}
```

## How to check if everything works
Just insert a breakpoint, run `:DapContinue` and you will see something like

![screenshot_2023-08-10_00-42-37_531868897](https://github.com/Zeioth/compiler.nvim/assets/3357792/f0c5c38d-79a4-463b-9a1d-c10afc7b02a7)

Congratulations, now you can compile and debug Go.

## Important for you to know
* You don't need any mason package.
* You don't need any plugin.
* You don't need to manually compile the program in debug mode before calling `DAP`. `dlv` do it automatically for you. 
* If you find any issue while configuring DAP, run `:DapSetLogLevel trace` and `:DapShowLog` to find the reason.