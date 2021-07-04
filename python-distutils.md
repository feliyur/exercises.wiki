* Entry points:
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
