Let's take a classical example of a native Node.js addon and create a CMake.js based module from it. Every native addon developer knows [NAN](https://github.com/rvagg/nan). It's an excellent C++ template library that provide an API that can be used to make native modules and is consistent across Node.js and io.js versions. So if you write your module by using NAN interfaces, it should compile with all supported versions even there are breaking API changes across them (and there are).

In repository of NAN module there is and example code of a native C++ addon that calculates PI asynchronously. It uses node-gyp of course of its build system, but let's take that C++ source and the test js code, and create a CMake.js based module from it.

Fist we need an empty directory of course. Put a package.json in it, give the module a nice name. 

```json
{
  "name": "cmake-js-tut-01-module",
  "version": "1.0.0",
  "description": "Native module calculating estimate of PI",
}
``` 
