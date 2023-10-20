The Javascript interpreter can be used to run Node programs.

![screenshot_2023-10-21_00-42-32_222255525](https://github.com/Zeioth/compiler.nvim/assets/3357792/8ed0e513-9c69-4562-80be-65297955b3e2)

## Troubleshooting
You must follow the file conventions from node projects. This mean having the next files on your working directory

* `tsconfig.json` Here you specify the Node version and ECMA version of the code you want to compile.
* `package.json`: This file is necessary to run `NPM install` and `NPM start`.

You can find examples of both [here](https://github.com/Zeioth/compiler.nvim/blob/main/tests/examples/javascript/npm/tsconfig.json) and [here](https://github.com/Zeioth/compiler.nvim/blob/main/tests/examples/javascript/npm/package.json).