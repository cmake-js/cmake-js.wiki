(WIP WIP WIP WIP)

# Native Modules

There are situations where module developers have to go down to native level. For example when there is a functionality required that is not available as a Node.js API, like threads in [Web Worker Threads](https://www.npmjs.com/package/webworker-threads) module, or when the purpose of the module is wrapping an already existing cross platform native library, like [node-sqlite3](https://github.com/mapbox/node-sqlite3).

Bundling native code in a module is not so easy. V8 isn't capable to compile C/C++ on-the-fly, so there are two options available. Put an already compiled binary into your module (in shared library format with `.node` extension), or put just the source code there and leave the compiling process as a requirement of installing the module.

To bundle an already compiled binary means to bundle a binary for each platform, for each architecture and for each Node.js/io.js runtime versions (which means node/v8/libuv API compinations) ever existed. This of course put a heavy burden on shoulders of module developers. They often choose to put in binaries for major platforms and runtimes, along with the source code that need to be compiled on other platforms.

The cheap sulution is just put in the source. Developers often go for this option, because they are hobbist, they make modules just for pleasure, and don't have time or money to assemble build machines.

So there are many essential Node.js modules where users of the given module have to compile the bundled C/C\+\+ source. To acieve this first they need a proper C/C\+\+ compiler toolchain available at the commandline. On Linux this is not a problem, it's (often) given. On Windows the easiest way to have this is to intall a free version of Visual C\+\+, which is a huge download and a long time install indeed. On Mac it is advised to use the proper Xcode Commandline Tools from Apple Developer Center, but if you don't have the most recent version of OSX, guessing the proper version is not so easy. So even you're a JavaScript deleloper who don't want to touch anything native ever, you gotta have a correctly configured C/C\+\+ build machine to work with Node.js platform.

Compiling some source files is just halfway on the route to have a shared library. There should be a project file describing what needs to compile by using which options and flags, and how to link result object files together, and there should be a system to process this project file. So there should be a build system. On Linux or other UNIX variants GNU Make is given. On Windows there is MS Build that compiles Visual Studio solution and project files. But Node.js is cross platform, so to compile their modules, a cross platform build system is needed.

# GYP

One day someone at Google decided that instead of use an already estabilished build system, it is a [good idea to develop their own](https://code.google.com/p/gyp/wiki/GypVsCMake) instead. That's how GYP born.



# CMake
# Ninja
# Clang
# IDE
# CMake.js