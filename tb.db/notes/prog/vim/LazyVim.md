Sure! Here's a **detailed Markdown guide** to help you understand and customize **LazyVim**, including the folder structure, plugin system, and how to safely extend or override its defaults.

---

# 🧠 LazyVim Customization Guide

## 📁 Folder Structure Overview

After installing LazyVim using the starter template, your Neovim config is organized like this:

```
~/.config/nvim/
├── init.lua
├── lua/
│   ├── config/
│   ├── plugins/
│   └── user/
└── lazy-lock.json
```

### 📄 `init.lua`

- Entry point for Neovim.
    
- Loads LazyVim and points to your config in `lua/`.
    

---

## 📂 Key Directories

### 🔧 `lua/config/` (Core LazyVim Configuration)

> ⚠️ **Don’t edit this directly.** It’s overwritten on updates.

Contains LazyVim defaults like:

- `autocmds.lua` – default autocmds
    
- `keymaps.lua` – core keymaps
    
- `options.lua` – vim.opt settings
    
- `lazy.lua` – plugin manager bootstrap and setup
    

These files are **the base layer**, which you can override using your own `user/` files.

---

### ✍️ `lua/user/` (Your Custom Config)

This is where **you write your own customizations**.

LazyVim merges files from `user/` with its defaults in `config/`.

Example:

- To override default options, create:
    
    ```
    lua/user/options.lua
    ```
    
- To define your own keymaps:
    
    ```
    lua/user/keymaps.lua
    ```
    

Each file should return a Lua function or table if applicable.

---

### 🔌 `lua/plugins/` (Plugin Declarations)

This folder includes:

- `core.lua` – LazyVim’s essential plugins
    
- `extras/` – Optional plugins you can enable (e.g. linting, testing, AI, etc.)
    
- Your own custom plugins can go in:
    
    ```
    lua/plugins/your_custom_file.lua
    ```
    

Each file here should **return a table or list of plugin specs**, like:

```lua
return {
  {
    "folke/tokyonight.nvim",
    opts = { style = "moon" },
  },
}
```

---

## 🌐 Default Plugins in LazyVim

Here's a categorized list of **preinstalled plugins**:

### 🔍 **UI & Fuzzy Finding**

|Plugin|Purpose|
|---|---|
|`nvim-telescope/telescope.nvim`|Fuzzy finding, live grep|
|`nvim-lualine/lualine.nvim`|Statusline|
|`folke/which-key.nvim`|Keybinding popups|
|`nvim-tree/nvim-tree.lua`|File tree UI|

---

### ✏️ **Code Editing & Completion**

|Plugin|Purpose|
|---|---|
|`nvim-treesitter/nvim-treesitter`|Syntax parsing|
|`hrsh7th/nvim-cmp`|Completion engine|
|`L3MON4D3/LuaSnip`|Snippets|
|`windwp/nvim-autopairs`|Auto-close brackets|
|`kylechui/nvim-surround`|Surround text objects|
|`lewis6991/gitsigns.nvim`|Git inline signs|

---

### ⚙️ **LSP & Formatting**

|Plugin|Purpose|
|---|---|
|`neovim/nvim-lspconfig`|Language Server setup|
|`jose-elias-alvarez/null-ls.nvim`|Formatter/linter integration|
|`mfussenegger/nvim-lint`|Lightweight linting|
|`nvimtools/none-ls.nvim`|Newer alternative to null-ls|

---

### 🎨 **Themes**

- `folke/tokyonight.nvim`
    
- `catppuccin/nvim`
    
- Many more available via plugin config
    

Set your preferred theme in:

```lua
-- lua/user/options.lua
vim.cmd.colorscheme("tokyonight")
```

---

## 🛠 How to Customize LazyVim

### 1. **Override Options**

```lua
-- lua/user/options.lua
return function()
  vim.opt.relativenumber = true
  vim.opt.wrap = false
end
```

### 2. **Add Keymaps**

```lua
-- lua/user/keymaps.lua
return function()
  local map = vim.keymap.set
  map("n", "<leader>ff", "<cmd>Telescope find_files<cr>", { desc = "Find files" })
  map("n", "<leader>e", "<cmd>NvimTreeToggle<cr>", { desc = "Toggle file tree" })
end
```

### 3. **Add or Override Plugins**

```lua
-- lua/plugins/custom.lua
return {
  {
    "folke/tokyonight.nvim",
    opts = {
      style = "night",
    },
  },
  {
    "tpope/vim-fugitive", -- Add git support
    event = "VeryLazy",
  },
}
```

### 4. **Disable Built-In Plugins (Optional)**

```lua
-- lua/plugins/disable.lua
return {
  { "nvim-neo-tree/neo-tree.nvim", enabled = false },
}
```

---

## 📎 Bonus Tips

### 🔁 Update Plugins

Run inside Neovim:

```
:Lazygit
:Lazy update
```

### 💻 Debug Startup Time

```
:Lazy profile
```

### 📁 Explore Plugin Specs

Browse the LazyVim plugin list:  
[https://github.com/LazyVim/LazyVim/blob/main/lua/lazyvim/plugins](https://github.com/LazyVim/LazyVim/blob/main/lua/lazyvim/plugins)

---

## 🧠 Recommended Reading

- Lazy.nvim docs: [https://github.com/folke/lazy.nvim](https://github.com/folke/lazy.nvim)
    
- LazyVim repo: [https://github.com/LazyVim/LazyVim](https://github.com/LazyVim/LazyVim)
    
- Neovim docs: `:help lua`
    

---

## ✅ Final Notes

LazyVim is designed to be _non-destructive_. You can always extend, override, or disable features without modifying core files.

Stick to the `user/` and `plugins/` folders for customization, and your setup will remain clean and upgradable.

---

Let me know if you'd like a custom example for a particular language (like Python, JavaScript, or Go), or help setting up AI/code tools in LazyVim!