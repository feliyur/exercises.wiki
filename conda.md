  | Command | Notes |
| --- | --- | 
| `conda info` | General info, location of venvs |
| `conda env list` | |
| Create a `<venv dir>/etc/conda/activate.d` or `.../deactivate.d` | Can put in activate/deactivate scripts |
| `conda clean -a` | Cleans package cache (and frees inodes). Does not happen automatically.  |
| `conda create -n "myenv" python=3.3.0 ipython` | Create with specific python version + ipython package (for example). |