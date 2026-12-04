# The Art of Navigating Files in the AI Age

Once you know how to [read a file](./2026-08-13-reading-a-file.md) from anywhere (e.g. Vim, Emacs, or the Linux command-line), the next thing you need to know is how to *navigate* that file.

In the age of AI, this is such a basic skill that it's barely even worth thinking about. After all, agents read and write the files, so why would you need to know how to navigate one?!

Well, as I've described in my [previous posts](./the-art-of-text-editing.md), I think a solid understanding of the fundamentals of text editing are as important now as they always have been. Perhaps more so since we're physically editing files less often.

So, if you can open a file using foundational and ubiquitous tools, how do you navigate those files? As per my previous posts, I'll walk through the basics of navigating files in vanilla Vim and Emacs, as well as the Linux command-line.


## Vim

Vim is a *modal* editor, which means it has different modes of operation depending on what you're trying to achieve. The default mode is *normal* mode which is intended for navigating a file. Other modes include *insert* and *visual*, which will be covered in later blog posts.

When you open a file in Vim, you will find yourself in *normal* mode. If for any reason you think you might have changed modes, just press `ESC` to return to it.

Just to recap, you can open a file with vanilla Vim as follows:

```bash
vim --clean /path/to/file.txt
```

In *normal* mode, you can navigate a file as follows:

| Action                      | Keys                     | Notes                                                           |
|--------------------------- |------------------------ |--------------------------------------------------------------- |
| Up/down line                | `k` / `j`                |                                                                 |
| Forward/backwards character | `l` / `h`                |                                                                 |
| Scroll up/down a page       | `Ctrl-b` / `Ctrl-f`      |                                                                 |
| Go to line number           | `<number> gg`            | E.g. `10gg` for line 10. Run `:set number` to show line numbers |
| Beginning/end of line       | `^` / `$`                |                                                                 |
| Start/end of file           | `Ctrl-Home` / `Ctrl-End` |                                                                 |

> 💡 You can use Vim's built-in help to remind yourself of these navigation commands by running `:help navigation`.


## Emacs

Emacs isn't modal like Vim (at least not in the same way!), so when you open a file you can edit and navigate it without switching modes. As a result, all of Emacs' navigation commands involve a `Ctrl` or `Alt` modifier key.

> ℹ️ Emacs keybindings are idiomatically described as `C-x` for `Ctrl-x`, and `M-x` for `Alt-x`.

The same navigation actions that we explored for Vim are listed below for Emacs:

| Action                      | Keys             | Notes           |
|--------------------------- |---------------- |--------------- |
| Up/down line                | `C-n` / `C-p`    |                 |
| Forward/backwards character | `C-f` / `C-b`    |                 |
| Scroll up/down a page       | `M-v` / `C-v`    |                 |
| Go to line number           | `M-g g <number>` | E.g. `M-g g 10` |
| Beginning/end of line       | `C-a` / `C-e`    |                 |
| Start/end of file           | `M-<` / `M->`    |                 |

> 💡 The Alt/Meta key may not work in some terminals, but Emacs offers the use of the `Esc` key as an alternative. For `M-x` rather holding `Alt` and pressing `x`, just *press* `Esc` followed by `x`. The `Esc` key doesn't need to be held down as a modifier in order to emulate `M-x`.


## Linux command-line

In the [previous post about reading files](./2026-08-13-reading-a-file.md), a variety of commands were presented for opening a file. In order to *navigate* a file from the command-line, we're going to use `less`.

You can browse a file with `less` by running:

```bash
less /path/to/file.txt
```

| Action                      | Keys          | Notes                                          |
|--------------------------- |------------- |---------------------------------------------- |
| Up/down line                | `C-p` / `C-n` |                                                |
| Forward/backwards character | N/A           | Only vertical navigation is supported          |
| Scroll up/down a page       | `M-v` / `C-v` |                                                |
| Go to line number           | `g<number>`   | E.g. `g10`. Run `less -N` to show line numbers |
| Beginning/end of line       | N/A           | Only vertical navigation is supported          |
| Start/end of file           | `M-<` / `M->` |                                                |

> 💡 For more information about the navigation commands available in `less`, read its Man page by running `man less`


## The art of&#x2026;navigating!

So there are the fundamentals of opening files in three foundational editors, and navigating their contents. The next post in this series will cover searching! 🔍
