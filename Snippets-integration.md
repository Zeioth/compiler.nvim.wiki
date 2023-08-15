If you use [LuaSnip](https://github.com/L3MON4D3/LuaSnip) or any other engine, you can install the snippets library [NormalSnippets](https://github.com/NormalNvim/NormalSnippets) to have auto completion when creating a `.solution.toml` file

```lua
  -- Lazy package manager example:
  -- Here we install NormalSnippets along with friendly-snippets.
  {
    "L3MON4D3/LuaSnip",
    dependencies = {
      "rafamadriz/friendly-snippets",
      "Zeioth/NormalSnippets",
      "benfowler/telescope-luasnip.nvim",
    },
    opts = {}
  },
```

## Example
![screenshot_2023-08-15_17-59-39_675242907](https://github.com/Zeioth/compiler.nvim/assets/3357792/afde4aac-9c92-4bb4-b7be-52c5ff7f86e5)

If you use [NormalNvim](https://github.com/NormalNvim/NormalNvim), this feature come preinstalled.