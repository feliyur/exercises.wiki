git rev-parse --show-toplevel



### Defining useful shortcuts:

From https://stackoverflow.com/questions/14753603/shortcuts-for-git-commands. 


Add to `.gitconfig`:

```
[alias]
  st = status
  ci = commit
  br = branch
  co = checkout
```


Add to .bashrc (or a sourced script):
``` bash
alias ga='git add'
alias gc='git commit -v'
alias gd='git diff'
alias gst='git status'

alias gco='git checkout'
alias gcm='git checkout master'

alias gb='git branch'
# view remote branches
alias gbr='git branch --remote'

alias gup='git pull --rebase'
alias gp='git push'
# push a newly created local branch to origin
alias gpsup='git push --set-upstream origin $(git_current_branch)'
```
