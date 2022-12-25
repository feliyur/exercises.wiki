| Key                                                                                                                                                                         | Functionality                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| i/Esc                                                                                                                                                                       | Enter / exit edit mode                                                                                                                            |
| :x                                                                                                                                                                          | Save and exit.                                                                                                                                    |
| :[range] s/replace/with/gc &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Search and replace with confirmation. Range can be a pair of start,end line or % for entire file. Drop c for no confirmation. Also [see here][2]. |
| :set tabstop=4 <br/>:set shiftwidth=4 <br/>:set expandtab                                                                                                                   | Set tab to 4 spaces. Following [this post][1]. Can add those commands to `$HOME/.vimrc` vertabim (without ':')                                                                                                   |
| h,j,k,l                                                                                                                                                                     | Movement, left, down, up, right respectively                                                                                                      |
| <kbd>Ctrl</kbd>+<kbd>d</kbd>,<kbd>u</kbd>,<kbd>e</kbd>,<kbd>y</kbd>| Move screen keeping cursor in place: half page down, up, one line down, up respectively. |
| :!\<bash command\>                                                                                                                                                            | Executes shell command. |
| :/\<search query string\>  | Search document (case sensitive). Can use `\c` before any character for case-insensitive search, at the end of the search for the entire string. |
| Shift+u / u (in visual mode)                                                                                                                                                | to upper / lower                                                                                                                                  |
| :set number, :set nonumber, :set number!, :set nu!                                                                                                                          | Show / hide / toggle line numbers.                                                                                                                |
| :set ro | switch to readonly mode (deletes .swp file). |
| :e! :edit! | Discard changes and reload current file. |
| q\<register\>\<sequence\>q | saves \<sequence\> as a macro in \<register\>. Macro can be invoked by @\<register\>. Last used macro can be repeated with @@ |
| [\<count\>]<kbd>ctrl</kbd>+<kbd>g</kbd> | Show current filename. If \<count\> > 1 is prepended, the entire path is shown. |
| <kbd>shift</kbd>+<kbd>k</kbd> | Show manpage of word under cursor |
| q[:,/,?] | Open command / search history. <kbd>Ctrl</kbd>+<kbd>F</kbd> command history from command mode. <kbd>Ctrl</kbd>+<kbd>w</kbd>,<kbd>c</kbd> to close. [see \[4\]][4] |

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

| | | 
| --- | --- | 
| :ls | show pane numbers |
| do, dp | diff obtain, diff put |
| 2do, 2dp  | obtain/put to buffer 2 |
| ctrl+w + ijkl | move among panes  |
| ]c, [c  | move to next, previous diff |
| :wa, :xa, :qa | write / save and exit / quit all |
| :diffupdate | recompute diff | 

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

[1]: https://stackoverflow.com/questions/2054627/how-do-i-change-tab-size-in-vim
[2]: https://www.linux.com/training-tutorials/vim-tips-basics-search-and-replace/
[3]: https://stackoverflow.com/questions/2019281/load-different-colorscheme-when-using-vimdiff
[4]: https://blog.sanctum.geek.nz/vim-command-window/