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
    ...
)
```


### Nice tools / tricks

- [Generate an animated GIF with Pillow](https://www.blog.pythonlibrary.org/2021/06/23/creating-an-animated-gif-with-python/)

