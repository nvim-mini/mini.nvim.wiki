### How to start nvim without session when `autoread` is `true`?

All "runtime" options in every 'mini.nvim' module can be [modified manually after setup](https://github.com/echasnovski/mini.nvim/blob/b0ba2b98ee63b4814fcfa7657dab9f72bc4cc7da/README.md?plain=1#L79) to take effect. So to do this, start Neovim with `nvim -c 'lua MiniSessions.config.autoread = false'`.