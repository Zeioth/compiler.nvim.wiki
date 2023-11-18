When [compiler.nvim](https://github.com/Zeioth/Compiler.nvim) detects a `package.json` file in the current working directory, Telescope will be populated with all its `script` entries.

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
![screenshot_2023-11-18_04-03-36_077009168](https://github.com/Zeioth/compiler.nvim/assets/3357792/89224303-e3af-47e5-a177-cf35d235fd42)

And this is the result
![screenshot_2023-11-18_04-03-26_249266649](https://github.com/Zeioth/compiler.nvim/assets/3357792/58d4e46a-1f4e-4204-999e-f2c09b47cbd0)

In the same way you can run hello world, you can execute any command necessary to build your program.

## More info
(optionally) You can define the next globals

| global | defaut value |
|--|--|
| `NODEJS_PACKAGE_MANAGER` | npm |

Example:
> let g:NODEJS_PACKAGE_MANAGER='yarn'

> Accepted values are `npm` and `yarn`.

Globals persist between Neovim sessions.