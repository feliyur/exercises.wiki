Tmux terms: each machine can run multiple tmux **sessions**. Each session can have multiple **windows** ("tabs"). Each window can be split to multiple **panes**. 

## Commands

Prefix is usually <kbd>Ctrl</kbd>+<kbd>b</kbd> (or sometimes <kbd>Ctrl</kbd>+<kbd>a</kbd>).

| Command                                                                                 | Effect                                                                         |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `tmux`                                                                                  | create new tmux session                                                        |
| prefix + <kbd>d</kbd>                                                                   | Detach from session                                                            |
| `tmux ls`                                                                               | list existing sessions  (recommendation: `alias tls=tmux ls`)                  |
| `tmux attach-session -t <session id>`                                                   | attach to existing session (recommendation: `alias ta=tmux attach-session -t`) |
| prefix + <kbd>%</kbd>, prefix + <kbd>"</kbd>                                            | Horizontal, vertical split pane                                                |
| prefix + <kbd>&#8592;</kbd>, <kbd>&#8593;</kbd>, <kbd>&#8594;</kbd>, <kbd>&#8595;</kbd> | Switch to a different pane.                                                    |
| prefix + <kbd>c</kbd>                                                                   | New window                                                                     |
| prefix + <kbd>n</kbd> / <kbd>p</kbd> / [number]                                         | Switch to next/previous/[number] window.                                       |
| prefix + <kbd>[</kbd>                                                                   | Switch to scroll mode (exit using q)                                           |
| prefix + <kbd>q</kbd>                                                                   | Show pane numbers.                                                             |
| prefix + <kbd>space</kbd>                                                               | Swap layout of panes (horizontal <==> vertical)                                |
| prefix + <kbd>x</kbd>                                                                   | Close / kill pane (`kill-pane` command).                                       |
| prefix + <kbd>,</kbd>                                                                   | Rename window.                                                                 |
| prefix + <kbd>&</kbd>                                                                   | Kill window.                                                                   |
| prefix + <kbd>D</kbd> (capital)                                                         | Shows a list to choose which simultaneously attached client to detach.         |
| `kill-session [-t id]`                                                                  | Take a wild guess ;)                                                           |
| prefix + <kbd>!</kbd>                                                                   | Break pane into a new window.                                                  |

Some commands starting with prefix can be run from the terminal replacing `prefix` with `tmux`.

## tmux plugin manager

https://github.com/tmux-plugins/tpm

``` bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

```

Put this at the bottom of ~/.tmux.conf ($XDG_CONFIG_HOME/tmux/tmux.conf works too):

``` bash
# List of plugins
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'

# Other examples:
# set -g @plugin 'github_username/plugin_name'
# set -g @plugin 'github_username/plugin_name#branch'
# set -g @plugin 'git@github.com:user/plugin'
# set -g @plugin 'git@bitbucket.com:user/plugin'

# Initialize TMUX plugin manager (keep this line at the very bottom of tmux.conf)
run '~/.tmux/plugins/tpm/tpm'

```

Reload TMUX environment so TPM is sourced:

``` bash
# type this in terminal if tmux is already running
$ tmux source ~/.tmux.conf
```



**tmux-resurrect:**

depends on [tmux plugin manager][1]

https://github.com/tmux-plugins/tmux-resurrect

Add plugin to the list of TPM plugins in `.tmux.conf`:

``` bash
set -g @plugin 'tmux-plugins/tmux-resurrect'
```

Hit `prefix + I` to fetch the plugin and source it. You should now be able to use the plugin.






[1]: https://github.com/tmux-plugins/tpm
