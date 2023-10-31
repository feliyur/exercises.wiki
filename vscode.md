## Downloading vscode-server manually

edited: May 2022. 

When remote-ssh is slow to load vscode-server can try to upload server to remote machine manually (e.g. if there is connection to it from another machine with internet). 

``` bash
wget  https://update.code.visualstudio.com/commit:c3f126316369cd610563c75b1b1725e0679adfb3/server-linux-x64/stable
```

Can check the commit id in vscode Help -> About. 

Copy it to your machine through ssh.

Unpack to `~/.vscode-server/bin/c3f126316369cd610563c75b1b1725e0679adfb3`
``` bash
target_dir=~/.vscode-server/bin/c3f126316369cd610563c75b1b1725e0679adfb3
mkdir -p $target_dir 
tar -xvf stable -C $target_dir    # target_dir must exist
pushd $target_dir
mv vscode-server-linux-x64/* ./ && rmdir vscode-server-linux-x64
rm stable
```

Solution taken [from here](https://stackoverflow.com/questions/56073276/how-can-i-install-vs-code-server-manually-and-tell-vs-code-remote).

## Attaching to tmux 
https://dev.to/techspresso/tmux-and-vscode-persist-terminals-for-productivity-and-profit-2nd1