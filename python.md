## Tensorboard 

```
export TMPDIR=/tmp/$USER; mkdir -p $TMPDIR; tensorboard serve --logdir="logs/root/dir (searches recursively)" --bind_all
```
The `--bind_all` argument is necessary in order to connect to tensorboard from another computer.

## Jupyter lab 

### Extensions 

| | | 
| --- | --- | 
| [jupyterlab vim](https://pypi.org/project/jupyterlab-vim/)    |     |


## Creating scripts / Entry points with distutils:
https://python-packaging.readthedocs.io/en/latest/command-line-scripts.html

``` python
setup(
    ...
    entry_points = {
        'console_scripts': ['funniest-joke=my.module:function'],
    }
    ...
)
```

