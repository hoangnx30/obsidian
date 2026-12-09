# M6 Neovim Snacks Explorer Environment File Visibility

Related: [[M6 Operations and Testing]].

## Diagnosis and correction — 2026-12-07

The local Neovim configuration uses LazyVim and folke/snacks.nvim. In /Users/hoangnguyen/.config/nvim/lua/plugins/snacks.lua, the floating explorer callback passed visibility options under pickers.sources.explorer to Snacks.explorer(). That nesting is not read as explorer picker options, so hidden/ignored .env files remained filtered.

Moved the existing hidden=true, ignored=false and include={".env*"} settings to the plugin opts.picker.sources.explorer table. This applies to standard and floating explorers. include overrides hidden/ignored filtering for matching .env variants while other Git-ignored files remain filtered. Floating layout and shortcut are preserved.

## Verification

A headless Neovim check loaded the actual installed Snacks plugin and custom callback, resolved picker options, and used the real explorer tree filter. Before the edit, ignored .env visibility failed. After the edit, .env and .env.local are visible even when ignored, .gitignore is visible, unrelated ignored node_modules remains filtered, and the floating layout preset remains select. Neovim should be reopened to load the updated plugin configuration. No environment file contents were read.

Reference: [Snacks Explorer documentation](https://github.com/folke/snacks.nvim/blob/main/docs/explorer.md). Explorer H toggles hidden files and I toggles Git-ignored files.
