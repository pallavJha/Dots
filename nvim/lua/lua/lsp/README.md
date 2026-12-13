# Neovim LSP shortcuts

## Code navigation

| Shortcut | Action |
| --- | --- |
| `Ctrl-]` | Jump to definition (via LSP tagfunc) |
| `Ctrl-t` | Return from a tag jump |
| `Ctrl-o` | Jump back in the jump list |
| `Ctrl-i` | Jump forward in the jump list |
| `grr` | Find references / usages |
| `gri` | Find implementations |
| `grt` | Jump to type definition |
| `gO` | List functions, classes and other document symbols |
| `K` | Show documentation and type information |
| `Ctrl-s` (Insert) | Show function signature / parameters |
| `Ctrl-x Ctrl-o` (Insert) | Trigger LSP completion |

## Diagnostics (errors and warnings)

| Shortcut | Action |
| --- | --- |
| `]d` | Next diagnostic |
| `[d` | Previous diagnostic |
| `]D` | Last diagnostic in buffer |
| `[D` | First diagnostic in buffer |
| `Ctrl-w d` | Show diagnostic at cursor in a floating window |
| `Ctrl-w Ctrl-d` | Same as above |

## Refactoring and formatting

| Shortcut / command | Action |
| --- | --- |
| `grn` | Rename symbol |
| `gra` | Code actions / quick fixes (Normal or Visual mode) |
| `gqq` | Format current line via LSP when supported |
| `gq` (Visual) | Format selected lines when supported |
| `:lua vim.lsp.buf.format()` | Format current buffer |

## Quickfix and location lists

Multiple LSP navigation results can appear in the quickfix list.

| Command | Action |
| --- | --- |
| `:copen` / `:cclose` | Open / close quickfix list |
| `:cn` / `:cp` | Next / previous quickfix result |
| `:lua vim.diagnostic.setqflist()` | List known diagnostics across buffers |
| `:lua vim.diagnostic.setloclist()` | List current buffer diagnostics |
| `:lopen` / `:lclose` | Open / close location list |
| `:lnext` / `:lprev` | Next / previous location list result |

Press `Enter` on a result to jump to its location.

## Other LSP commands

| Command | Action |
| --- | --- |
| `:lua vim.lsp.buf.declaration()` | Go to declaration, if supported |
| `:lua vim.lsp.buf.workspace_symbol()` | Search symbols across workspace |
| `:checkhealth vim.lsp` | Check LSP configuration and attached servers |
| `:lua vim.print(vim.lsp.get_clients({bufnr = 0}))` | Inspect servers attached to current buffer |
| `:verbose nmap grr` | Inspect a key mapping and its source |
| `:help lsp-defaults` | Built-in LSP shortcuts for installed version |
| `:help diagnostic-defaults` | Built-in diagnostic shortcuts |

## Optional custom shortcuts

Not built in; add these only if desired. `gd` otherwise performs Vim's local declaration search.

```lua
vim.keymap.set('n', 'gd', vim.lsp.buf.definition)
vim.keymap.set('n', '<leader>f', vim.lsp.buf.format)
```

| Shortcut | Action |
| --- | --- |
| `gd` | LSP go to definition |
| `<leader>f` | Format current buffer |

## Common workflow

- Explore code: `Ctrl-]` → `Ctrl-t` (or `Ctrl-o`).
- Find usages: `grr` → navigate results with `:cn` / `:cp`.
- Fix errors: `]d` → `Ctrl-w d` → `gra`.
- Refactor: `grn` → enter new name.

## References

- [Neovim LSP documentation](https://neovim.io/doc/user/lsp.html#lsp-defaults)
- [Neovim diagnostics documentation](https://neovim.io/doc/user/diagnostic.html#diagnostic-defaults)
- [Neovim 0.11 changes](https://neovim.io/doc/user/news-0.11.html)

