## About

There are many tutorials about creating and debugging native node addons. They are about [creating some files by hand,
edit them in your favorite text editor, build an addon from them by using commandline and node-gyp](http://www.benfarrell.com/2013/01/03/c-and-node-js-an-unholy-combination-but-oh-so-right/), and [fight against its bugs in gdb commandline (http://blogs.encamina.com/returnvalue/2014/07/09/enmarcha-debugging-node-js/). But come on, it's 21st Century, can't we use our favorite C++ IDE to do it?! This tutorial shows you how to use [QT Creator](http://doc.qt.io/qtcreator/)  (my favourite C++ IDE) for creating, building, testing and debugging native node addons. (There will be tutorials for CLion, KDevelop and Visual Studio in the future.)

![](pictures/tutorial02/01 - QT Creator.png)

## Creating the project

Before doing anything, please install cmake-js:

```
npm install -g cmake-js
```

We're gonna create the [PI calculator addon from the first tutorial](https://github.com/unbornchikken/cmake-js/wiki/TUTORIAL-01---Creating-a-native-module-by-using-CMake.js-and-NAN).

First step is to create a new project based on template of **Non-Qt Project/Plain C++ Project (CMake Build)**.

![](pictures/tutorial02/02 - Create Project.png)

Give it a nice name, and put it into an empty folder.

![](pictures/tutorial02/03 - Name and dir.png)

We're creating the debug build first, so when QT Creator asks for **Build directory**, enter `<project folder>/debug-build/`.

![](pictures/tutorial02/04 - Build location.png)

Then we'll land on **Run CMake** window, pick a generator for your desire.

![](pictures/tutorial02/05 - Run CMake Window.png)

The Arguments are provided by cmake-js. Launch a terminal, go to you project folder, then write:

```
cmake-js print-configure --debug
```

This will print cmake configure command, something like this:

```
cmake /home/gabor/sandbox/qt-creator-node-addon -GNinja -DCMAKE_LIBRARY_OUTPUT_DIRECTORY="/home/gabor/sandbox/qt-creator-node-addon/build/Debug" -DCMAKE_BUILD_TYPE="Debug" -DCMAKE_JS_INC="/home/gabor/.cmake-js/iojs-x64/v1.6.4/src;/home/gabor/.cmake-js/iojs-x64/v1.6.4/deps/v8/include;/home/gabor/.cmake-js/iojs-x64/v1.6.4/deps/uv/include" -DCMAKE_C_COMPILER="clang" -DCMAKE_CXX_COMPILER="clang++"
```

Since QT Creator will tell for CMake where is your project reside and what generator have you chosen, so those argument won't be required. Mark the printed command from after the -G... argument, and copy it to the clipboard, then paste it into QT Creator **Run CMake** window's **Arguments** text box. From the above I'm pasting:

```
-DCMAKE_LIBRARY_OUTPUT_DIRECTORY="/home/gabor/sandbox/qt-creator-node-addon/build/Debug" -DCMAKE_BUILD_TYPE="Debug" -DCMAKE_JS_INC="/home/gabor/.cmake-js/iojs-x64/v1.6.4/src;/home/gabor/.cmake-js/iojs-x64/v1.6.4/deps/v8/include;/home/gabor/.cmake-js/iojs-x64/v1.6.4/deps/uv/include" -DCMAKE_C_COMPILER="clang" -DCMAKE_CXX_COMPILER="clang++"
```

Then click to **Run CMake** button, then to **Finish** button.

![](pictures/tutorial02/06 - CMake Ran.png)

Congratulations, the project has been created and configured for building the debug version. (We'll add release configuration later.)

![](pictures/tutorial02/07 - Da Project.png)

*In progress.*