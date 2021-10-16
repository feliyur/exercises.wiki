## Tensorboard 

Default port: 6006. Port mapping to remote connect: `ssh <tensorboard server ip> -L<local-port>:localhost:6006` (and use the `--bind_all` argument). 

```
export TMPDIR=/tmp/$USER; mkdir -p $TMPDIR; tensorboard serve --logdir="logs/root/dir (searches recursively)" --bind_all
```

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

