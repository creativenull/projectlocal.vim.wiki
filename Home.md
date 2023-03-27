## How to use

### Setup config using JSON

The simplest way to setup a project configuration will be to use a JSON file.

Below is an example that sets up `volar` (a LSP server for vue files/projects) for neovim for the first time, and then setup `prettier` (a code formatter tool) via [null-ls plugin](https://github.com/jose-elias-alvarez/null-ls.nvim). Please check the docs over in `:help projectlocal-json-config` on how to setup for nvim-lsp, null-ls and more (ale, efmls, diagnosticls, vim global variables).

https://user-images.githubusercontent.com/3767728/228005311-76397e30-081e-4993-9cbd-f6c20c57fb6a.mp4

### Setup config using Lua

If you need more fine tuning that is not provided by the JSON file above, you can then opt for using a lua file for neovim.

Below is an example that sets up `volar` (a LSP server for vue files/projects) for neovim via [lspconfig plugin](https://github.com/neovim/nvim-lspconfig) for the first time, and then setup `prettier` (a code formatter tool) via the [ALE plugin](https://github.com/dense-analysis/ale).

https://user-images.githubusercontent.com/3767728/228002293-5800804f-487a-4cb5-8647-b536f31b715b.mp4

### Setup config using Vimscript

For those that are using vim, you can write those fine tuning configuration using a vimscript file, if in case the JSON file doesn't provide what you need.

Here is an example of setting up `prettier` (a code formatter tool) via the [ALE plugin](https://github.com/dense-analysis/ale) and then changing the formatter to `xo` (another code formatter tool).

https://user-images.githubusercontent.com/3767728/227998589-7a6091d7-5431-4921-b648-9e80b6b588d8.mp4