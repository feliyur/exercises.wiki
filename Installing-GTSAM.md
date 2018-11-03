GTSAM ([bitbucket repository][1]) is a C++ library for information fusion in robotics, based on optimization in factor graph representation, developed at Georgia Tech. 

# Build from scratch 
## Windows
Documentation from 03 Nov 2018. Building on Windows 10 Home, x86-64. Current GTSAM version: 3.2.1 

[Install file][1] states requirements

> - BOOST version 1.43 or greater 
> - Cmake version 2.6 or higher
>  
> Tested compilers: 
> - MSVC 2010, 2012
> - MSVC 2013 is not yet supported because it cannot build the serialization module
  of Boost 1.55 (or earlier). 

MSVC 2012 is vs11 (see mapping e.g. [here][3]). I will use the latter with boost version 1.55.0, and my existing Cmake 3.12.1 installation. 

### Building boost
- download [boost 1.55.0][5]
- Make sure you have MSVC 2012 (vs11) **with update 5 (latest)**. Otherwise no support for C99, boost (complete) build will fail with e.g. missing `inttypes.h`
- See [my building-boost wiki page][4] 

[1]:https://bitbucket.org/gtborg/gtsam/src/develop/
[2]:https://bitbucket.org/gtborg/gtsam/src/develop/INSTALL
[3]:https://en.wikipedia.org/wiki/Microsoft_Visual_Studio#History
[4]:https://github.com/feliyur/exercises/wiki/Building-Boost
[5]:https://www.boost.org/users/history/version_1_55_0.html