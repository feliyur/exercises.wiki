## Interfacing Alternatives 
Python has a [native interfacing-to-C support][2]. Alternative, more powerful methods are mentioned [here][1] include ctypes, SWIG, boost.python, and [pybind11][3] (mentioned as a newer and actively developed alternative to boost.python). [This][4] discusses the differences of boost.python vs. SWIG. 

## Interfacing using boost.python
[Excellent tutorial here][1]. Requires boost.python binaries and CMake. For building/obtaining boost, can [see my wiki page][5]


[1]: http://www.flanusse.net/interfacing-c++-with-python.html
[2]: https://docs.python.org/3.7/extending/extending.html
[3]: https://pybind11.readthedocs.io/en/master/
[4]: https://dev.lsstcorp.org/trac/wiki/SwigVsBoostPython
[5]: https://github.com/feliyur/exercises/wiki/Building-Boost