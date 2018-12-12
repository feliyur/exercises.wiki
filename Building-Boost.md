[Boost is a set of C++ libraries][1] extending the C++ standard library with additional cross-platform functionality. Boost is required in building from source of many established libraries. To link against boost, typically one needs to provide: 
1. include directory, dependent on boost version, typically in `boost_version_root/boost`
2. lib directory, typically `boost_version_root/stage/lib`. Must match the include's version, as well as be compatible with current compiler.
    - As usual, linking can be static or dynamic (shared library). In the latter case, dll/so files must be copied with the resultant binary or be found on system path. On windows, .lib files are also found in `stage/lib`. 

CMake has a built-in FindBoost script (invoked by `find_package(boost ...)`). 

## Building Boost 

Building takes the following commands: 
```
cd <boost_version_root>
./bootstrap   # sets up the boost build engine
./b2 <build-options> stage # runs boost build, copies results into stage directory
```
Boost binaries are built in `boost_version_root/bin.v2` (can reuse for subsequent builds), then copied into stage directory. 

Typical (recommended) parameters for b2: `./b2 --address-model=64 --build-type=complete` (build 64 bit binaries, 4 versions of each {static/dynamic runtime} x {static/dynamic target}). 

Additional parameters can be configured in `project-config.jam` or `user-config.jam`. 

### Windows

#### Visual Studio
Native tools


#### mingw-w64
JetBrains CLion as of 2018.3.1 does not support debugging with visual studio. Hence 
define=MS_WIN64 (see [here][4]) cxxflags="-D_hypot=hypot" (see [here][5])
```
bootstrap
.\b2 --toolset=msvc-11.0 address-model=64 link=static stage
```

[Here][3] is a simple explanation of options. 

[1]: https://en.wikipedia.org/wiki/Boost_(C%2B%2B_libraries)
[2]: https://boostorg.github.io/build/manual/develop/index.html
[3]: http://informilabs.com/building-boost-32-bit-and-64-bit-libraries-on-windows/
[4]: https://alexadotlife.com/blog/2013/10/13/boost-python-mingw64/
[5]: https://stackoverflow.com/questions/10660524/error-building-boost-1-49-0-with-gcc-4-7-0/12124708#12124708