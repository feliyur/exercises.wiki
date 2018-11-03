GTSAM ([bitbucket repository][1]) is a C++ library for information fusion in robotics, based on optimization in factor graph representation, developed at Georgia Tech. 

## Build from scratch 
### Windows
Documentation from 03 Nov 2018. Building on Windows 10 Home, x86-64. Current GTSAM version: 3.2.1 

[Install file][1] states requirements

> - BOOST version 1.43 or greater 
> - Cmake version 2.6 or higher
>  
> Tested compilers: 
> - MSVC 2010, 2012
> - MSVC 2013 is not yet supported because it cannot build the serialization module
  of Boost 1.55 (or earlier). 

MSVC 2012 is vs11 (see mapping e.g. [here][3])

[1]:https://bitbucket.org/gtborg/gtsam/src/develop/
[2]:https://bitbucket.org/gtborg/gtsam/src/develop/INSTALL
[3]:https://en.wikipedia.org/wiki/Microsoft_Visual_Studio#History