[Boost is a set of C++ libraries][1] essentially extending the C++ standard library with more advanced cross-platform capabilities, such as serialization, file i/o, networking, multi-threading, data structures, 

```
bootstrap
.\b2 --toolset=msvc-11.0 address-model=64 link=static stage
```

[Here][3] is a simple explanation of options. 

[1]: https://en.wikipedia.org/wiki/Boost_(C%2B%2B_libraries)
[2]: https://boostorg.github.io/build/manual/develop/index.html
[3]: http://informilabs.com/building-boost-32-bit-and-64-bit-libraries-on-windows/