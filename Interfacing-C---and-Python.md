## Interfacing Alternatives 
Python has [native interfacing-to-C support][2]. Alternative, more powerful methods are mentioned [here][1] include ctypes, SWIG, boost.python, and [pybind11][3] (mentioned as a newer and actively developed alternative to boost.python). [This][4] discusses the differences of boost.python vs. SWIG. 

Edit Feb 2019: pybind11 seems superior to boost.python because it is much lighter, does not depend on boost (which was the reason to its development in the first place). SWIG supports interfacing C/C++ to other scripting languages as well.

Edit Aug 2019: cython provides a possibly fuller support of C++11 features than boost.python / SWIG. 

## Interfacing using boost.python
Requires boost.python binaries and CMake. For building/obtaining boost, can [see my wiki page][5]. 
- Basic example: https://www.boost.org/doc/libs/1_67_0/libs/python/doc/html/tutorial/index.html
- Exposing classes: https://www.boost.org/doc/libs/1_63_0/libs/python/doc/html/tutorial/tutorial/exposing.html
    - Also, [excellent tutorial here][1]. 


## On Ubuntu 16.04 (and older)
For boost_python3 support need to upgrade to cmake 3.12 and newer. [Should not touch][6] the system's CMake (__removing it may erroneously delete some of ROS's files__). Instead, should install a newer CMake (in some private dir) and use it from there, [as described][6] and [here][7] (but without the `purge`).

Download cmake: 
``` bash 
version=3.13
build=2
cd <installation directory>
wget https://github.com/Kitware/CMake/releases/download/v3.13.2/cmake-$version.$build.tar.gz
tar -xzvf cmake-$version.$build.tar.gz
```

Build and install to prefix: 
``` bash
cd cmake-$version.$build
make 
make install
```

Add to path (e.g. .bashrc): 
``` bash
export PATH=$HOME/cmake-install/bin:$PATH
export CMAKE_PREFIX_PATH=$HOME/cmake-install:$CMAKE_PREFIX_PATH
```

## Troubleshooting

| Error message / symptom | Solution | 
| --- | --- |
| _ImportError: Module not found/ no module named xxx_ |  possible cause - wrong filename extension. Must be `.pyd` on windows, `.so` on linux |
| _ImportError: dynamic module does not define init function_ <BR /> ImportError: dynamic module does not define module export function (PyInit_xxx) |  filename different from module name declared by `BOOST_PYTHON_MODULE`. On Linux often caused by .so/.a files being prefixed with `lib`. Either add the `lib` prefix to `BOOST_PYTHON_MODULE`, or add `set_target_properties(xxx PROPERTIES PREFIX "")` to `CMakeLists.txt`. |
| SystemError: initialization of &lt;library&gt; raised unreported exception | Need to import any depedent modules before. (e.g. if module uses gtsam library, which is also directly used from python, need to import gtsam before importing module. |
| | Lacking export of identifier used in interface (BOOST_PYTHON_MODULE block). E.g. ClsModelFake1 exported class inherits from ClsModel, which is not exported.  |
| |In python3 using boost.python a plethora of initialization-time errors are reported by python as "unreported exception". |
| Segfault on library import | Incompatibility with dependent libraries. E.g. module uses a library compiled with a different/incompatible `Eigen` library version. |




[1]: http://www.flanusse.net/interfacing-c++-with-python.html
[2]: https://docs.python.org/3.7/extending/extending.html
[3]: https://pybind11.readthedocs.io/en/master/
[4]: https://dev.lsstcorp.org/trac/wiki/SwigVsBoostPython
[5]: https://github.com/feliyur/exercises/wiki/Building-Boost
[6]: https://answers.ros.org/question/293119/how-can-i-updateremove-cmake-without-partially-deleting-my-ros-distribution/
[7]: https://anglehit.com/how-to-install-the-latest-version-of-cmake-via-command-line/