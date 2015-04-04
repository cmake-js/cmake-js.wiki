## About

Let's take a classical example of a native Node.js addon and create a CMake.js based module from it. Every native addon developer knows [NAN](https://github.com/rvagg/nan). It's an excellent C++ template library that provides an API that can be used to make native modules and is consistent across Node.js and io.js versions. So if you write your module by using NAN interfaces, it should compile with all supported versions even there are breaking API changes across them (and there are).

In repository of NAN module there is an example code of a native C++ addon that calculates PI asynchronously. It uses node-gyp of course of its build system, but let's take that C++ source and the test js code, and create a CMake.js based module from it.

## Package and dependencies

Fist we need an empty directory of course. Put a package.json in it, give the module a nice name. 

```json
{
  "name": "cmake-js-tut-01-module",
  "version": "1.0.0",
  "description": "Native module calculating estimate of PI"
}
``` 

Install NAN and CMake.js:

```
npm install nan --save
npm install cmake-js --save
```

**Note:** *Because CMake.js isn't bundled to Node.js or io.js distributions like node-gyp, global `cmake-js` command won't be available when consumer application/module installs our `cmake-js-tut-01-module`. So we have to add it our module as a dependency to make sure it will be available for compiling during installation.*

## The C++ source

Make an src directory and put there *.cc and *.h files from the [NAN addon example module](https://github.com/rvagg/nan/tree/master/examples/async_pi_estimate). If we manage to compile those as a shared library with .node extension, then we're done, it will be requireable from JavaScript side. 

## CMakeLists.txt

`CMakeLists.txt` file is the CMake project-file (like makefile or a VisualStudio sln). We should put it at least into your project's root folder, but there can be other `CMakeLists.txt` files in other project folders describing contents of them.

So how should this CMakeLists.txt file to look to get our addon compiled? Since CMake.js do it's compilation process with only invoking CMake commands, we have the full CMake potential to develop your native addon module, anything is supported without restrictions. But because of this, we should tell to CMake in our project root's `CMakeLists.txt` file, that we are building a node addon. So the minimal `CMakeLists.txt` file that capable of build node addons is look like this:

 