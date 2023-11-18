When [compiler.nvim](https://github.com/Zeioth/Compiler.nvim) detects a `package.json` file in the current working directory, Telescope will be populated with all its `add_executable` and `add_custom_target` entries.

## Hello world
Create a package.json file in your working directory and copy/paste this:
```json
{
  "name": "hello-world-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js"
  }
}
```

Now let's create the file we are building on the example above: Create `index.js` in the same directory.
```javascript
console.log("Hello, World!");
```

When you open the compiler you will see the option to run it
![screenshot_2023-11-18_03-15-22_046195642](https://github.com/Zeioth/compiler.nvim/assets/3357792/6eb9009b-8308-41d1-b297-0e7ea1f0a496)

And this is the result
![screenshot_2023-11-18_03-16-00_517985199](https://github.com/Zeioth/compiler.nvim/assets/3357792/d3295c15-3660-4d66-8d10-d3f2f6fba3a4)

In the same way you can run hello world, you can execute any command necessary to build your program.

## More info
(optionally) You can define the next globals

| global | defaut value |
|--|--|
| `NODEJS_PACKAGE_MANAGER` | npm |

Example:
> let g:NODEJS_PACKAGE_MANAGER='yarn'

Globals persist between Neovim sessions.