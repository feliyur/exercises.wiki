## Virtual environments

[See here](https://stackoverflow.com/questions/41573587/what-is-the-difference-between-venv-pyvenv-pyenv-virtualenv-virtualenvwrappe/41573588) for an overview of various packages to manage virtual envs in python. 

Starting with `python 3.3` there's a built-in module `venv` to manage virtual environments. It can create a virtual environment at a provided  location. 

### Virtualenvwrapper
The tool `virtualenvwrapper` builds over the above virtual environment capability. It stores virtual environments in a single pre-defined location and provides scripts to manipulate them - list, create and remove, activate, and more. 

[Installation is desribed here](https://virtualenvwrapper.readthedocs.io/en/latest/install.html). Shortly, run 
```
pip install virtualenvwrapper
```

This would normally have installed `virtualenvwrapper` for your user (as it didn't get write permission to system site-packages). This creates scripts in `$HOME/.local/bin` which then needs to be added to path for the scripts to be found - which can be done in `.bashrc`. There it is also worth to specify the **full path** to python for which `virtualenvwrapper` has been installed. In all, need to add the following three lines to `.bashrc`, adapting them as required:

```
export PATH="$PATH:$HOME/.local/bin"
export VIRTUALENVWRAPPER_PYTHON=/usr/local/bin/python3
source virtualenvwrapper.sh
```




## Tensorboard 

Command to launch: 

```
export TMPDIR=/tmp/$USER; mkdir -p $TMPDIR; tensorboard serve --logdir="logs/root/dir (searches recursively)" --bind_all
```

Default port: 6006. To remote connect use the `--bind_all` argument, and either open https://<tensorboard server ip>:<port> or use port mapping: `ssh <tensorboard server ip> -L<local-port>:localhost:6006` (and use the `--bind_all` argument). 


## Jupyter lab 

```
pip install jupyterlab 
```

#### Adding virtual environment kernel

```
pip install ipykernel
python -m ipykernel install --user --name myenv
```


#### Remote connection

Default port: 8888. To remote connect, must use port mapping through ssh: 
```
ssh <jupyterlab server ip> -L<local-port>:localhost:8888
```

### Extensions 

| | | 
| --- | --- | 
| [jupyterlab vim](https://pypi.org/project/jupyterlab-vim/)    |     |

#### vim mode
[Key bindings documentation](https://pypi.org/project/jupyterlab-vim/)

## Creating scripts / Entry points with distutils:
https://python-packaging.readthedocs.io/en/latest/command-line-scripts.html

``` python
setup(
    ...
    entry_points = {
        'console_scripts': ['funniest-joke=my.module:function'],
    }
    scripts = ['path/to/script/file.sh'] # (path w.r.t. setup.py)
    ...
)
```

Further docs [here](https://stackoverflow.com/questions/774824/explain-python-entry-points).

## Tensorflow 

### Debugging

To step into a model, look into `eager_execution` parameter of `model.compile()`. 

To step into a dataloader, do:

```
import pydevd

def dataloader_function_to_debug():
    pydev.settrace(suspend=False)
```

possibly need also to set number of workers = 0 when creating the dataloader. 

## Optuna

### Running remote

MySQL default port: 3306

``` bash
sudo apt-get install mysql-client
ssh -N -L<local port>:localhost:3306 <sql server host>
```
Then check that can connect
```
mysql -u <sql database user> -p -h 127.0.0.1 -P <local port>
```
The corresponding url should look like:
```
mysql://<sql database user>@127.0.0.1:<local port>/<database name>
```

## pandas

```
import pandas as pd
df = pd.DataFrame(...)
```

| | |
| --- | --- |
| `df.iterrows()` |  |
| `df.iteritems()` | Iterate over columns. |
| `pd.concat([df_a, df_b], axis=1)` | Concatenate rows / horizontally (`axis=1`) or columns / vertically (`axis=0`). |
| `df.loc[<condition>]` | Select rows by condition (binary vector) |
| `df.iloc[indexes]` | Select rows by integer index |
| `pd.read_csv(<filename>)` | Read csv as a dataframe |
| `df.to_csv(<filename>)` | Save dataframe to csv |
| `df.transpose()` | |
| `df.to_list()`, `df.to_numpy()` | |

## Quirks

When using `pip install -e` the installed path is added to a certain file `./lib/python3.8/site-packages/easy-install.pth` (if inside a venv, under its root) - and subsequently turns out in `sys.path`. 

In Jupyter notebook, when running system commands with `!` note that commands run inside the environment jupyter lab had been launched in (and not necessarily in the environment of the selected kernel).


## Nice tools / tricks

- [Generate an animated GIF with Pillow](https://www.blog.pythonlibrary.org/2021/06/23/creating-an-animated-gif-with-python/)
- [Visualization example snippets](https://dataviz.dylancastillo.co/)
- `nvitop` / `nvtop`: top command for nvidia gpus
