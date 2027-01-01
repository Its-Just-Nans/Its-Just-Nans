---
title: Vim && Neovim
sidebar_name: Vim
description: Vim and Neovim shortcuts
keywords: vim, neovim, shortcuts
---

- <https://www.vim.org/>
- <https://neovim.io/>

## Survival

- `h`, `j`, `k`, `l`: move cursor
- `i`: enter insert mode
- `ESC`: leave current mode
- `ESC` + `:wq`: write and quit
- `ESC` + `:q!`: quit (force)

## Moving cursor

```txt
# move cursor
h j k l

# move relative
8j
# will move 8 line down

G # go to last line
gg # go to first line
5G # go to line 5

w  # move to beginning of next word
b  # move to previous beginning of word
e  # move to end of word
W  # move to beginning of next word after a whitespace
B  # move to beginning of previous word before a whitespace
E  # move to end of word before a whitespace

0  # move to beginning of line
$  # move to end of line
_  # move to first non-blank character of the line
g_ # move to last non-blank character of the line
f<char> # to next <char>;     cursor lands on <char> (same line)
F<char> # to previous <char>; cursor lands on <char> (same line)
t<char> # to next <char>;     cursor lands before (same line)
T<char> # to previous <char>; cursor lands after (same line)

# you can combine
df" # delete to " and "
dt" #delete to "
d% # delete to the pair bracket/parenthesis

. # repead the delete
; # repeat the find
```
- `CTRL` + `o`: Jump to last position
- `CTRL` + `i`: Jump to reverse last position

## Moving cursor

- `H`: move cursor to top of screen
- `M`: move cursor to middle of screen
- `L`: move cursor to bottom of screen
- `zz`: move view pane to middle this line
- `zt`: move view pane to top this line
- `zb`: move view pane to bottom this line
- `CTRL+y`: move cursor view pane up
- `CTRL+e`: move cursor view pane down

## Normal mode to insert mode

- `i`: (insert) enter insert mode (before cursor)
- `a`: (append) enter insert mode (after cursor)
- `I`: insert at the start of the line (before the first word)
- `A`: append at the end of the line (after the last word)
- `u`: undo
- `gi`: go to last insert

## Inside insert mode

- `CTRL` + `a`: increment number on the line
- `CTRL` + `x`: decrement number on the line
- `CTRL` + `r`: undo undo
- `CTRL` + `r`: insert register
- `CTRL` + `r` + `=`: evaluate and insert (easing calculation)
- `CTRL` + `e`: insert the char below the cursor
- `CTRL` + `y`: insert the char above the cursor
- `CTRL` + `w`: delete words that you just typed
- `CTRL` + `h`: delete chars that you just typed
- `CTRL` + `o`: escape insert mode for one command (the next one)
- `CTRL` + `t`: tab the current line
- `CTRL` + `d`: untab the current line
- `CTRL` + `i`: insert a tab
- `CTRL` + `m`: insert newline
- `CTRL` + `a`: insert previously inserted text
- `CTRL` + `v`: insert the value of the key
- `CTRL` + `m`: insert newline
- `CTRL` + `n`: next match completion
- `CTRL` + `p`: previous match completion
- `CTRL` + `x` and `CTRL` + `f`: insert filename (of current dir)
- `CTRL` + `x` and `CTRL` + `f`: insert filename (of current dir)
- `CTRL` + `y`: accept the completion

## Visual Mode

- `va{`: select the text between `{`
- `o`: move to the end or start of selection
- `gv`: reselect last selection

## Edition

- `C` - delete to the end of line
- `ci[` - or ci" ci( # change between the char
- `ciw` - inner word
- `daw` - word and space
- `J` - collapse next line with space
- `gJ` - collapse next line without space
- `gU` - maj
- `gUiw` - maj current word
- `g~` - inverse on the deplacement
- `g~$` - inverse until end of line
- `dap` - delete paragraph and line
- `dip` - delete paragraph
- `gq` - reformat
- `gqip` - reformat inner paragraph

## Search

- `/<word>`: search then enter then n and N
- `?<word>`: search before then enter
- `//`: redo the search
- `*`: search the current word
- `%`: jump to bracket pair
- `ma`: place a marker
- `'a`: go to marker

## Shortcuts Normal mode

- `x`: delete character
- `ro`: replace current letter by `o`
- `dd`: delete and copy line
- `yy`: copy (yank) a line
- `p`: paste after cursor
- `P`: paste before cursor

## Selection

- `v`: select inside line (complete with `h` or `l`)
- `V`: select lines (complete with `j` or `k`)
- `CTRL` + `v`: start visual bloc
- `gh`: character-wise select mode
- `gH`: line-wise select mode
- `gCtrl-h`: block-wise select mode
- `y`: copy selection
- `d`: delete selection

## Windows

```vim
# switch between splits
CTRL-w h
CTRL-w j
CTRL-w k
CTRL-w l
```

## System clipboard

You should have a clipboard util like `xclip` installed

- `"*y`: copy on mouse clipboard
- `"*p`: paste on mouse clipboard
- `"+y`: copy on system clipboard
- `"+p`: paste on system clipboard

## Registers

- `:registers` or `:reg`: view the registers
- The unnamed register `""`
- The numbered registers `"0-9`: previously copied things
- The small delete register `"-`
- The named registers `"a` `"b`..`"z`
- The read-only registers `":` `".` `"%`
- The alternate file register `"#`
- The expression register `"=`
- The selection registers `"*` and `"+`
- The black hole register `"_`
- The last search pattern register `"/`

## Macros

- `q<register><commands>q`: record a macro
- `@<register>`: then to play it
- `@@`: replay the replayed macro

## Commands

- `:s/toto/tata`: replace current line
- `:%s/toto/tata/g` - replace in file
- `:%s/toto/tata/gc` - ask yes no before replacing
- `:g/WORD/d` - delete all lines with WORD
- `:g@WORD@d` - delete all lines with WORD (change of delimiter)
- `:v/WORD/d` - delete all lines without WORD (or `:g!/`)
- `:g/word/g/name/d` - execute on line with word and name
- `:g/word/normal <keys>` - execute on line with word
- `:g/word/normal @a` - execute a macro on line with word
- `1G!Gsort` - sort a file
- `:sort` - sort file
- `:sort u` - sort unique
- `:set tw=20` - set width
- `:set nowrap` - to disable wrap lines
- `:set wrap` - to enable wrap lines
- `:new filename.ext` -  open/create file in new tab
- `:vert new filename.ext` -  open/create file in new vertical split
- `:%y+` - # copy full file
- `:bd` - close the buffer
- `:close` - close the window
- `:w ++p` - write file and create directories
- `:r file.txt` - read and insert a file
- `:!echo 1` - launch shell commands
- `:r !echo 1` - launch shell commands and capture output in the file (will insert 1)
- `:w !cmd` - write to external
- `:windo !git add %` - do the command on windows
- `:mksession`: save the session (windows disposition)
- `:source session.vim`: load the session (or `vim -S sessions.vim`)
- `:set sessionoptions?`: check what you save on the session
- `:wviminfo`: write a viminfo file
- `:set nofixendofline` and `:set noendofline`: get ride of the last newline

## Format json

Select the json with shift + V then run

- `:!jq`: to prettify
- `:!jq -c`: to uglify

## Windows

- `CTRL+w`: windows shortcut
- `CTRL+w` + `n`: new window (or `:new`)
- `CTRL+w` + `CTRL+v`: split window (or `:vs`)
- `CTRL+w` + `l`: move to right window
- `CTRL+w` + `j`: move to down window
- `CTRL+w` + `v`: open a new vertical split (`:vsplit`)
- `CTRL+w` + `s`: open a new horizontal split (`:split`)
- `CTRL+w` + `c`: close window
- `CTRL+w` + `o`: current window the only screen

## Tabs

- `:tabnew file.txt`: Open file.txt in a new tab
- `:tabclose`: Close the current tab
- `:tabnext`: Go to next tab
- `:tabprevious`: Go to previous tab
- `:tablast`:  Go to last tab
- `:tabfirst`: Go to first tab
- `gt`: go to next tab
- `gT`: go to previous tab

## Comment

- `gcc`: Comment line
- `{Visual}gc`: Comment or uncomment the selected line(s).

## Tags

```sh
# generate tags
ctags -R --exclude=node_modules .
```

- `CTRL+]`: jump to the tag
- `:tag NAME`: jump to the tag

## Fold

- `zf`: with a selection, create a fold
- `zfj`: fold 2 lines
- `zfip`: fold paragraph
- `zfG`: fold to end of file
- `zfa{`: fold between `{}`
- `zo`: open the fold
- `zc`: close the fold
- `za`: toggle a fold
- `zR`: open all folds
- `zM`: close all folds
- `:set foldmethod?`: see the current fold method
  - `foldmethod=manual`: default one
  - `foldmethod=indent`: fold on indent, combine with `shiftwidth`
  - `foldmethod=expr`: fold on exp, combine with `foldexpr`
  - `foldmethod=syntax`: fold on syntax
  - `foldmethod=diff`: fold on diff
  - `foldmethod=marker`: fold on marker, combine with `foldmarker`
- `:mkview`: save the folds
- `:loadview`: restore the folds

## Links

- <https://stackoverflow.com/a/1220118>
- <https://stackoverflow.com/a/2559262>

