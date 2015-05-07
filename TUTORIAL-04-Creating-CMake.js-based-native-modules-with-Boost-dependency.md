# About

## Boost vs Node

Everyone knowns about [Boost](http://www.boost.org/). It's the base of almost all C++ projects out there. But using it in native node addons was not so easy (until now). It's a huge download that can be accessible by navigating through the infamous [Sourceforge Crapware Screen](http://sourceforge.net/projects/boost/files/boost/1.58.0/). After downloading, you will get the source files, bundled with [Jam based build system](http://www.perforce.com/resources/documentation/jam) that is impossible to integrate with node-gyp.

So, if you wanted to create a native node module with Boost dependency, then you had the only option that to write down somewhere in the readme that your module requires Boost 1.x, and that's it. Your module consumers had to install Boost 1.x, compile it, set some environment variables pointing to their installation, and hope for that works with your module. There is not a miracle that there is no Boost based native node module exists ... yet.

The good news there is hope. With [CMake.js](https://www.npmjs.com/package/cmake-js) you can create native modules with Boost dependency. If your module consumer has the appropriate Boost version installed, then your module will use that. If not, then [boost-lib](https://github.com/unbornchikken/boost-lib) module downloads [Boost from Github](https://github.com/boostorg), compiles the required libraries (only the required ones), and your module will use that installation. Everything is automatic and as fast as possible. A typical Boost installation with one required library takes about 1.5 minutes, and that's required only once, any following module installations will use that version.

## In this tutorial

This tutorial shows you how to create a Node.js module which runs the Fibonacci example of the [Boost.Coroutine](http://www.boost.org/doc/libs/1_58_0/libs/coroutine/doc/html/index.html) module. It computes the first 8 Fibonacci number by using a generator lambda expression and returns the result as a string to Node.js. There's gonna be a Mocha based unit test that verifies the result.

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
    NanScope();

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
    NanReturnValue(NanNew<String>(ss.str().c_str()));
}

void InitAll(Handle<Object> exports) {
  // Method that returns the generated Fibonacci sequence as a string:
  exports->Set(NanNew<String>("fibo"),
    NanNew<FunctionTemplate>(Fibo)->GetFunction());
}

NODE_MODULE(addon, InitAll)
```

To be continued, stay tuned ...