# About

## Boost vs Node

Everyone knowns about [Boost](http://www.boost.org/). It's the base of almost all C++ projects out there. But using it in native node addons was not so easy (until now). It's a huge download that can be accessible by navigating through the infamous [Sourceforge Crapware Screens](http://sourceforge.net/projects/boost/files/boost/1.58.0/). After downloading, you will get the source files, bundled with [Jam based build system](http://www.perforce.com/resources/documentation/jam) that is impossible to integrate with node-gyp.

So, if you wanted to create a native node module with Boost dependency, then you had the only option that to write down somewhere in the readme that your module requires Boost 1.x, and that's it. Your module consumers had to install Boost 1.x, compile it, set some environment variables pointing to their installation, and hope for that works with your module. There is not a miracle that there is no Boost based native node module exists ... yet.

The good news there is hope. With [CMake.js](https://www.npmjs.com/package/cmake-js) you can create native modules with Boost dependency. If your module consumer has the appropriate Boost version installed, then your module will use that. If not, then [boost-lib](https://github.com/unbornchikken/boost-lib) module downloads [Boost from Github](https://github.com/boostorg), compiles the required libraries (only the required ones), and your module will use that installation. Everything is automatic and as fast as possible. A typical Boost installation with one required library takes about ~1.5 minutes, and that has to be done only once, any following module installations will use that deployment.

## In this tutorial

This tutorial shows you how to create a Node.js module which runs the Fibonacci example of the [Boost.Coroutine](http://www.boost.org/doc/libs/1_58_0/libs/coroutine/doc/html/index.html) module. It computes the first 10 Fibonacci number by using a generator lambda expression and returns the result as a string to Node.js. There's gonna be a Mocha based unit test that verifies the result.

# First steps

Create an empty directory for your module. Put in a `package.json` file with the following content:

```json
{
  "name": "cmake-js-tut-04-boost-module",
  "version": "1.0.0",
  "description": "CMaje.js based native module having Boost.Coroutine dependency"
}
```

# C++ source

Create a directory named `src`, and put in a source file named `addon.cpp` with the following content:

```C++
#include <nan.h>
#include <boost/coroutine/all.hpp>
#include <sstream>

using v8::FunctionTemplate;
using v8::Handle;
using v8::Object;
using v8::String;

NAN_METHOD(Fibo) {
    // Lambda from the Fibonacci example:
    boost::coroutines::asymmetric_coroutine<int>::pull_type source(
        [&](boost::coroutines::asymmetric_coroutine<int>::push_type& sink) {
            int first = 1, second = 1;
            sink(first);
            sink(second);
            for (int i = 0; i < 8; ++i)
            {
                int third = first + second;
                first = second;
                second = third;
                sink( third);
            }
        });

    // Write the results to a string stream:
    std::stringstream ss;

    bool first = true;
    for (auto i : source) {
        if (!first) {
            ss << " ";
        }
        else {
            first = false;
        }
        ss << i;
    }

    // Return it to node engine
    info.GetReturnValue().Set(Nan::New<String>(ss.str().c_str()).ToLocalChecked());
}

void InitAll(Handle<Object> exports) {
  // Method that returns the generated Fibonacci sequence as a string:
  exports->Set(Nan::New<String>("fibo").ToLocalChecked(),
    Nan::New<FunctionTemplate>(Fibo)->GetFunction());
}

NODE_MODULE(addon, InitAll)
```

It's a very simple module, which has a fibo method returning the result of Fibonacci example from Boost.Corutine. To build this, we need Boost headers, compiled Boost.Corutine library which depends on Boost.Context, Boost.Thread, Boost.Chrono and Boost.System libraries.

# NPM Modules

To compile and use the above, you need the followind npm modules:

```
npm install nan --save
npm install cmake-js --save
npm install boost-lib --save
npm install bindings --save
```

And for executing tests you need Mocha:

```
npm install mocha --save-dev
```

# CMakeLists.txt

CMakeLists.txt is the project file like binding.gyp. Create it in the project's root folder, and enter the following content:

```cmake
cmake_minimum_required(VERSION 3.2)

# Name of the project (will be the name of the plugin)
project (addon)

# Boost dependency

# Include BoostLib module
file(GLOB_RECURSE boostlib_cmake_path "${CMAKE_CURRENT_SOURCE_DIR}/node_modules" "BoostLib.cmake")
list(GET boostlib_cmake_path 0 boostlib_cmake_path)
get_filename_component(boostlib_cmake_path "${boostlib_cmake_path}" DIRECTORY)
SET(CMAKE_MODULE_PATH "${CMAKE_MODULE_PATH};${boostlib_cmake_path}")
include(BoostLib)

# C++11 required for actual Boost versions.
if(UNIX)
    SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
endif()

# Locate/Download Boost (semver)
require_boost_libs(">= 1.58.0" "coroutine")
include_directories(${Boost_INCLUDE_DIRS})

# Essential include files to build a node addon,
# you should add this line in every CMake.js based project.
include_directories(${CMAKE_JS_INC})

# Declare the location of the source files
file(GLOB SOURCE_FILES "src/*.cpp")

# This line will tell CMake that we're building a shared library
# from the above source files
# named after the project's name
add_library(${PROJECT_NAME} SHARED ${SOURCE_FILES})

# This line will give our library file a .node extension without any "lib" prefix
set_target_properties(${PROJECT_NAME} PROPERTIES PREFIX "" SUFFIX ".node")

# Essential library files to link to a node addon,
# you should add this line in every CMake.js based project.
# Define Boost dependencies there.
target_link_libraries(${PROJECT_NAME} ${CMAKE_JS_LIB};${Boost_LIBRARIES})
```

Notable changes that you can see compared to the [first tutorial](https://github.com/unbornchikken/cmake-js/wiki/TUTORIAL-01-Creating-a-native-module-by-using-CMake.js-and-NAN):

- **minimum CMake version is 3.2**: to wrap Jam build system in a way that works with ninja, CMake 3.2+ is needed ([ExternalProject_Add - BUILD_BYPRODUCT option](http://www.cmake.org/cmake/help/v3.2/module/ExternalProject.html))
- **include(BoostLib) stuff**: Boost dependency manager is implemented as a CMake Module. It's actually installed by npm, so it's in node_modules folder. You have to include it to CMakeLists.txt file.
- **C++11**: You need C++11 for supporting lambda expressions. In Visual Studio 2013 it's given, but for GNU compiler or clang, it should be switched on.
- **require_boost_libs(...)**: this is the actual CMake function that locates/downloads the given Boost version. The first argument is the required version's semver specification like that you can use in package.json. In the second argument you can specify required Boost's to-be-compiled libraries separated by semicolon. Enter `""` if you need header only libraries.
- **include Boost_INCLUDE_DIRS**: require_boost_libs assigns Boost include path to Boost_INCLUDE_DIRS variable, you have to register it as include path.
- **link Boost_LIBRARIES**: require_boost_libs assigns Boost libraries to Boost_LIBRARIES variable, you have to link your target against them.

# Finishing the package

It's time to tell npm that your module is using CMake.js. Because CMake.js is not bundled with npm (yet?), you have to specify an install script that compiles your module during install. And while your're here don't forget to add a test command. Soo add the following key to `package.json`:

```json
"scripts": {
    "install": "cmake-js compile",
    "test": "mocha tests"
}
```

Cool. If you do an npm install now, then npm will install required modules, and after invokes CMake.js, which will setup Boost dependency, and compiles your addon binary (see the [first tutorial](https://github.com/unbornchikken/cmake-js/wiki/TUTORIAL-01-Creating-a-native-module-by-using-CMake.js-and-NAN) for details). So, go to you module's root folder, and enter:

```
npm install
```

And pray. You'll see something like this:

![](pictures/tutorial04/npminstall.png)

It will took around 1.5 minutes to install on first time, because Boost has to be downloaded and its appropriate libraries has to be installed. But any following CMake.js based installation that requires the previously installed Boost version will use that instead of doing the install procedure over and over again. Actually the given Boost version will be installed into you home/.cmake-js directory.

# Finishing the module

You have an addon built (that's the addon.node file in the Release directory), let's make it accessible from outside. Place an index.js file into your module folder with the following content:

```js
module.exports = require("bindings")("addon");
```

And that's it. If your module gets installed then result of `require("cmake-js-tut-04-boost-module")` will be the compiled addon (see the [first tutorial](https://github.com/unbornchikken/cmake-js/wiki/TUTORIAL-01-Creating-a-native-module-by-using-CMake.js-and-NAN) for details).

# Adding the unit test

Create a folder named `tests`. Place `testAddon.js` file into it with the following content:

```js
"use strict";
/* global it,describe */
var addon = require("..");
var assert = require("assert");

describe("Boost Based Addon", function() {
    it("should return Fibonacci sequence", function() {
        var result = addon.fibo();
        assert.equal(result, "1 1 2 3 5 8 13 21 34 55");
    });
});
```

It's time to run it, enter:

```
npm test
```

The result should be:

![](pictures/tutorial04/testresult.png)

*Notice: if you're in Windows with io.js, then `npm test` command will fail. That's because of [issue #751](https://github.com/iojs/io.js/issues/751). We have to wait for [roadmap's issue #9](https://github.com/iojs/roadmap/issues/9) to happen. As a workaround, instead of `npm test` enter `iojs node_modules\mocha\bin\mocha tests`. That will do.*

# Downloads

The example module of this article is available on Github.

```
git clone https://github.com/unbornchikken/cmake-js-tut-04-boost-module
```

# Summary

I have shown you that there is nothing is easier than use Boost in your native modules. It of course will increase compile time of your module, but for Boosts parts, that happens only once. This means if you use Boost, you don't have to develop and bundle in-house utility code in all of your modules that increase requred effort and compile time for each install. Just use that is already there and already an industry standard.