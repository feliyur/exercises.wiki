### Basic functions

| Key                                                                                                                                                                         | Functionality                                                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| i/Esc                                                                                                                                                                       | Enter / exit edit mode                                                                                                                                              |
| :x                                                                                                                                                                          | Save and exit.                                                                                                                                                      |
| :[range] s/replace/with/gc &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Search and replace with confirmation. Range can be a pair of start,end line or % for entire file. Drop c for no confirmation. Also [see here][2].                   |
| :set tabstop=4 <br/>:set shiftwidth=4 <br/>:set expandtab                                                                                                                   | Set tab to 4 spaces. Following [this post][1]. Can add those commands to `$HOME/.vimrc` vertabim (without ':'). Can use `:retab` to update document to new setting. |
| h,j,k,l                                                                                                                                                                     | Movement, left, down, up, right respectively                                                                                                                        |
| ` `` ` or <kbd>Ctrl</kbd>+<kbd>o</kbd>, <kbd>Ctrl</kbd>+<kbd>i</kbd>                                                                                                        | Jump back, forward                                                                                                                                                  |
| <kbd>Ctrl</kbd>+<kbd>d</kbd>,<kbd>u</kbd>,<kbd>e</kbd>,<kbd>y</kbd>                                                                                                         | Move screen keeping cursor in place: half page down, up, one line down, up respectively.                                                                            |
| :!\<bash command\>                                                                                                                                                          | Executes shell command.                                                                                                                                             |
| :/\<search query string\>                                                                                                                                                   | Search document (case sensitive). Can use `\c` before any character for case-insensitive search, at the end of the search for the entire string.                    |
| Shift+u / u (in visual mode)                                                                                                                                                | to upper / lower                                                                                                                                                    |
| :set number, :set nonumber, :set number!, :set nu!                                                                                                                          | Show / hide / toggle line numbers.                                                                                                                                  |
| :set ro                                                                                                                                                                     | switch to readonly mode (deletes .swp file).                                                                                                                        |
| :e! :edit!                                                                                                                                                                  | Discard changes and reload current file.                                                                                                                            |
| q\<register\>\<sequence\>q                                                                                                                                                  | saves \<sequence\> as a macro in \<register\>. Macro can be invoked by @\<register\>. Last used macro can be repeated with @@                                       |
| [\<count\>]<kbd>ctrl</kbd>+<kbd>g</kbd>                                                                                                                                     | Show current filename. If \<count\> > 1 is prepended, the entire path is shown.                                                                                     |
| <kbd>shift</kbd>+<kbd>k</kbd>                                                                                                                                               | Show manpage of word under cursor                                                                                                                                   |
| q[:,/,?]                                                                                                                                                                    | Open command / search history. <kbd>Ctrl</kbd>+<kbd>F</kbd> command history from command mode. <kbd>Ctrl</kbd>+<kbd>w</kbd>,<kbd>c</kbd> to close. [see \[4\]][4]   |
| `:%!python -m json.tool`                                                                                                                                                    | Fix json file formatting                                                                                                                                            |
| `set foldmethod=<method>` or `set fdm=...`                                                                                                                                  | For `method` one of `syntax`, `indent` [and more][8]. Fold using `za` unfold using `zo`. Fold all `zM`, unfold all `zR`, level by level `zm`, `zr`.                 |
| :set paste <br/> :set nopaste <br/> :set paste!                                                                                                                             | Toggle autoindenting to allow paste text preserving spaces. Can also `set pastetoggle=<F3>` in `.vimrc`                                                             |
| \<pane number\> <kbd>ctrl</kbd>+<kbd>w</kbd> <kbd>ctrl</kbd>+<kbd>w</kbd>                                                                                                   | Jump to pane number (can check with `:ls`).                                                                                                                         |
| `so <filename>`                                                                                                                                                             | Reload file. Use `:so $MYVIMRC` to reload configuration.                                                                                                            |

Go to definition / search word under cursor docs: https://vim.fandom.com/wiki/Go_to_definition_using_g


### Tab pages and Windows
Compiled from [here][5] (also see for more commands) and [here][6]. Note that it's enough to write just enough command characters for vim to disambiguate, e.g. `tabe` or `tabf` instead of `tabedit` or `tabfind`.

|                                                                                    |                                                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `-p` argument when starting vim                                                    | opens each given file in a separate tab                                                                                                                                                                                                                |
| `:tabedit {file}`                                                                  | edit specified file in a new tab                                                                                                                                                                                                                       |
| `:tabnew`                                                                          | Open a new empty file (buffer) in a new tab                                                                                                                                                                                                            |
| `:tabfind {file}`                                                                  | open a new tab with filename given, searching the 'path' to find it                                                                                                                                                                                    |
| `:tabclose [{i}]`                                                                  | Close current tab (if i not given) or i-th tab                                                                                                                                                                                                         |
| `:tabonly`                                                                         | close all other tabs (shown only the current tab)                                                                                                                                                                                                      |
| `:sp {file}`                                                                       | creates a new window (horizontal split) in the current tab editing the specified file. `vsp` creates vertical split                                                                                                                                    |
| <kbd>Ctrl</kbd>+<kbd>w</kbd>,[s,v,q]                                               | Splits window horizontally, vertically, closes window                                                                                                                                                                                                  |
| <kbd>Ctrl</kbd>+<kbd>w</kbd>,[<kbd>h</kbd>,<kbd>j</kbd>,<kbd>k</kbd>,<kbd>l</kbd>] | Switches windows in direction of movement                                                                                                                                                                                                              |
| <kbd>Ctrl</kbd>+<kbd>w</kbd>,<kbd>Ctrl</kbd>+<kbd>w</kbd>                          | Switches windows                                                                                                                                                                                                                                       |
| `:set [windo] scb` or `:set [windo] scrollbind`                                    | Sets synchronized scrolling. Can do for desired windows separately, or use `windo` which applies for all open windows. Unset with `set no scb`. Can toggle with `scb!`.                                                                                |
| `:tab sp {file}`                                                                   | opens above split in a new tab                                                                                                                                                                                                                         |
| `:enew`                                                                            | Open a new empty buffer in the current window.                                                                                                                                                                                                         |
| `:tab split`                                                                       | copy the current window to a new tab of its own                                                                                                                                                                                                        |
| `gt`, `gT`, `{i}gt`                                                                | Go to next / previous tab / tab in position i                                                                                                                                                                                                          |
| `tabs`                                                                             | list all tabs including their displayed windows                                                                                                                                                                                                        |
| <kbd>Ctrl</kbd>+<kbd>w</kbd>,<kbd>c</kbd>                                          | Closes current window                                                                                                                                                                                                                                  |
| `gf`                                                                               | To open file under cursor. <kbd>Ctrl</kbd>+<kbd>w</kbd>, `gf` opens file in new tab. <kbd>Ctrl</kbd>+<kbd>w</kbd>, <kbd>Ctrl</kbd>+<kbd>f</kbd> opens in horizontal split. <kbd>Ctrl</kbd>+<kbd>w</kbd>, `vgf` opens in vertical split  [Reference][9] |


#### Useful shortcuts for jumping between panes:
add this to `~/.vimrc`
```
  nnoremap <C-J> <C-W>j
  nnoremap <C-K> <C-W>k
  nnoremap <C-H> <C-W>h
  nnoremap <C-L> <C-W>l
```

[Source here](https://stackoverflow.com/a/16700959)

### Unicode support

```
" switch to right-to-left mode 
:set rl
" switch to left-to-right mode
:set norl
```

Can also tell vim that the terminal is in charge of text direction, 
if the terminal supports bidi(rectional).
```
:set termbidi
```

When using inside `tmux` may need to run with `tmux -u` for unicode to display correctly.

## vimdiff 

|                                        |                                                                              |
| -------------------------------------- | ---------------------------------------------------------------------------- |
| :ls                                    | show pane numbers                                                            |
| do, dp                                 | diff obtain, diff put                                                        |
| 2do, 2dp                               | obtain/put to buffer 2                                                       |
| ctrl+w + ijkl                          | move among panes                                                             |
| ]c, [c                                 | move to next, previous diff                                                  |
| :wa, :xa, :qa                          | write / save and exit / quit all                                             |
| :diffupdate                            | recompute diff                                                               |
| `:windo diffthis` and `:windo diffoff` | Enter / exit diff mode ([equivalent to][7] `(:diff, :diffopt, :scrollbind)`) |

#### Set as git mergetool
```
git config --global merge.tool vimdiff
```

#### Color schemes
Default vimdiff colorscheme often shows lousily (e.g. diff text invisible). To change that, can add to `${HOME}/.vimrc` (\" is a comment):

``` vim
if &diff
"   colorscheme github
"   colorscheme molokai
    colorscheme evening
endif
```

(or just run `:colorscheme xxx` inside vimdiff). 
Might need to download the theme first, e.g. 
```
curl -fLo ~/.vim/colors/molokai.vim --create-dirs https://raw.githubusercontent.com/tomasr/molokai/master/colors/molokai.vim
curl -fLo ~/.vim/colors/github.vim --create-dirs https://raw.githubusercontent.com/endel/vim-github-colorscheme/master/colors/github.vim
```

[(Much) more details on stackoverflow][3].

### Default view when merging
 The top left buffer (LOCAL) is how the file looked in your target branch (what you are merging into). The top right buffer (REMOTE) is how the file looked in your source branch (where you are merging from). The middle buffer (BASE) is the common ancestor of the two (so you can compare how the left and right versions have diverged from each other). [Source here](https://stackoverflow.com/a/14905137).

## Troubleshooting 

|                                                      |                                                           |
| ---------------------------------------------------- | --------------------------------------------------------- |
| In terminator, can't copy text when editing with vim | Use `set mouse=v` in vim command mode or inside `.vimrc`. |
| Selecting for copy-paste not workin as expected      | `echo ":set mouse-=a" >> ~/.vimrc`                              |

[1]: https://stackoverflow.com/questions/2054627/how-do-i-change-tab-size-in-vim
[2]: https://www.linux.com/training-tutorials/vim-tips-basics-search-and-replace/
[3]: https://stackoverflow.com/questions/2019281/load-different-colorscheme-when-using-vimdiff
[4]: https://blog.sanctum.geek.nz/vim-command-window/
[5]: https://vim.fandom.com/wiki/Using_tab_pages
[6]: https://superuser.com/questions/486532/how-to-open-files-in-vertically-horizontal-split-windows-in-vim-from-the-command
[7]: https://stackoverflow.com/questions/1092685/scrolling-down-both-parts-of-a-split-window-at-the-same-time-in-vim
[8]: https://vim.fandom.com/wiki/Folding#Manual_folding
[9]: https://vi.stackexchange.com/questions/3364/open-filename-under-cursor-like-gf-but-in-a-new-tab-or-split