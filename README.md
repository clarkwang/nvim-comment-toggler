[packer.nvim]: https://github.com/wbthomason/packer.nvim
[lazy.nvim]: https://github.com/folke/lazy.nvim

# How it works

Press the trigger key (default `#`) in normal mode to toggle comments on the current line, based on your cursor position:

- **Cursor near the start of the line** (within the first `N` characters, where `N` is the comment marker length):
  - If the line starts with the comment marker, remove it.
  - Otherwise, if the line is not empty, add the comment marker at the beginning of the line.
- **Cursor further into the line** (past the first `N` characters):
  - Checks the `N` characters immediately **before** the cursor.
  - If they are the comment marker, replace them with `N` spaces.
  - If they are `N` spaces, replace them with the comment marker.
  - Otherwise, leave the line unchanged.

This lets you toggle both unindented comments (at column 1) and indented comments in place without losing indentation.

After toggling, the cursor automatically moves down one line (`j`). You can also use a count (e.g., `5#`) to toggle multiple consecutive lines at once.

The comment marker is taken from your `filetypes.<ft>.marker` config if set; otherwise, it is detected automatically from Neovim's `commentstring`.

See the [demo video][demo].

[demo]: https://github.com/clarkwang/nvim-comment-toggler/issues/1

# Install/setup

## Example with [packer.nvim]

~~~
use { 'clarkwang/nvim-comment-toggler',
    config = function()
        require'comment-toggler'.setup{
            default_key = '#',
            filetypes = {
                c = {
                    marker = '//',
                },
                lua = {},
                python = {},
                sh = {},
                tmux = {},
                yaml = {},
            },
        }
    end,
}
~~~

## Example with [lazy.nvim]

~~~
plugins = {
    ...

    { 'clarkwang/nvim-comment-toggler',
        opts = {
            default_key = '#',
            filetypes = {
                c = {
                    marker = '//',
                },
                lua = {},
                python = {},
                sh = {},
                tmux = {},
                yaml = {},
            },
        },
    }
    
    ...
}

require'lazy'.setup(plugins, { lazy.nvim opts here })
~~~

## Manual

~~~
require'comment-toggler'.setup{
    default_key = '#',
    filetypes = {
        c = {
            marker = '//',
        },
        lua = {},
        python = {},
        sh = {},
        tmux = {},
        vim = { key = '"' },
        yaml = {},
    },
}
~~~
