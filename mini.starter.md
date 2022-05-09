### How to make custom mappings for Starter buffer?

Use `MiniStarterOpened` event to make buffer-local mappings. Example of using `<Left>` and `<Right>` arrow keys to move between items:

```lua
vim.cmd([[
  augroup MiniStarterKeymaps
    au!
    au User MiniStarterOpened nmap <buffer> <Left> <Cmd>lua MiniStarter.update_current_item('next')<CR>
    au User MiniStarterOpened nmap <buffer> <Right> <Cmd>lua MiniStarter.update_current_item('prev')<CR>
  augroup END
]])
```