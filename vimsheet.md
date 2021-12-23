| Key                                                                                                                                                                         | Functionality                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| i/Esc                                                                                                                                                                       | Enter / exit edit mode                                                                                                                            |
| :x                                                                                                                                                                          | Save and exit.                                                                                                                                    |
| :[range] s/replace/with/gc &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Search and replace with confirmation. Range can be a pair of start,end line or % for entire file. Drop c for no confirmation. Also [see here][2]. |
| :set tabstop=4 <br/>:set shiftwidth=4 <br/>:set expandtab                                                                                                                   | Set tab to 4 spaces. Following [this post][1].                                                                                                    |
| h,j,k,l                                                                                                                                                                     | Movement, left, down, up, right respectively                                                                                                      |
| :!<bash command>                                                                                                                                                            |                                                                                                                                                   |
| Shift+u / u (in visual mode)                                                                                                                                                | to upper / lower                                                                                                                                  |
| :set number, :set nonumber, :set number!, :set nu!                                                                                                                          | Show / hide / toggle line numbers.                                                                                                                |
| :set ro | switch to readonly mode (deletes .swp file). |
| :e! :edit! | Discard changes and reload current file. |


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

#### Color schemes
Default vimdiff colorscheme often shows lousily (e.g. diff text invisible). To change that, can add to `${HOME}/.vimrc` (\" is a comment):

``` vim
if &diff
"   colorscheme github
"   colorscheme molokai
    colorscheme evening
endif
```

Might need to download the theme first, e.g. 
```
curl -fLo ~/.vim/colors/molokai.vim --create-dirs https://raw.githubusercontent.com/tomasr/molokai/master/colors/molokai.vim
curl -fLo ~/.vim/colors/github.vim --create-dirs https://raw.githubusercontent.com/endel/vim-github-colorscheme/master/colors/github.vim
```

(or just run `:colorscheme xxx` inside vimdiff). 

[(Much) more details on stackoverflow][3].



[1]: https://stackoverflow.com/questions/2054627/how-do-i-change-tab-size-in-vim
[2]: https://www.linux.com/training-tutorials/vim-tips-basics-search-and-replace/
[3]: https://stackoverflow.com/questions/2019281/load-different-colorscheme-when-using-vimdiff