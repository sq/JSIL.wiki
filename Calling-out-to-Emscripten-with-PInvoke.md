It's possible to have JSIL-compiled C# code interact with Emscripten-compiled C/C++ code in the browser, using the PInvoke interface as you normally would. This is still pretty experimental!

There is a [minimal sample program](https://github.com/sq/MinimalPInvoke) with working PInvoke for reference purposes.

### Compiling C/C++ code with emcc

See the [emscripten documentation](http://kripken.github.io/emscripten-site/docs/compiling/Building-Projects.html#building-projects). For exposing functions to JSIL, you'll want to mark them with ```EMSCRIPTEN_KEEPALIVE```. C++ example:

```c++
#ifdef __EMSCRIPTEN__
#include <emscripten.h>
#define export(T) extern "C" T EMSCRIPTEN_KEEPALIVE 
#else
#define export(T) extern "C" __declspec(dllexport) T
#endif

export(int) Add(int a, int b) {
    return a + b;
}
```

There are emcc compiler options that you'll want to provide, so a basic command line will look like this:

```bash
emcc -s MODULARIZE=1 -s EXPORT_FUNCTION_TABLES=1 clib.cpp -o clib.js
```

* ```-s MODULARIZE=1``` ensures that multiple emscripten modules can be loaded within a single page. JSIL uses this to properly handle scenarios where you are using multiple different DLLs.
* ```-s EXPORT_FUNCTION_TABLES=1``` makes all the functions in your module available from outside. JSIL uses this to locate them and call them directly without having to go through emscripten's (very slow, limited) foreign call interface (```ccall```, ```cwrap```, etc.)

You may also want to use the following option(s):
* ```-s RESERVED_FUNCTION_POINTERS=n``` reserves a fixed-size table inside your emscripten module for function pointers. Doing this allows you to allocate native function pointers from managed C# delegates, for callbacks and the like. Setting this number too low (or not setting it at all) will cause any code manipulating native function pointers to fail.

### Loading your emscripten-compiled DLL at runtime

For a native dll called `clib`, you would create a manifest file `clib.dll.manifest.js` containing the following:

```js
if (typeof (contentManifest) !== "object") { JSIL.GlobalNamespace.contentManifest = {}; };

contentManifest["clib.dll"] = [
    ["NativeLibrary", "../../MinimalPInvoke/clib.js"]
];
```

You will also want to add an entry to [jsilConfig](https://github.com/sq/JSIL/wiki/jsilConfig) telling it where to find the manifest, e.g.:

```js
jsilConfig.manifests = [
    "MinimalPInvoke.exe",
    "../../clib.dll"
]
```

Note that the NativeLibrary path is relative to the ```libraryRoot``` specified in [jsilConfig](https://github.com/sq/JSIL/wiki/jsilConfig), while the manifest path is relative to ```manifestRoot```.

### Limitations

Emscripten has an entirely separate heap and memory management system to JSIL. This means that you cannot meaningfully pass an ```IntPtr``` via PInvoke if it refers to memory allocated by .NET code. An ```IntPtr``` which is received from emscripten and passed back to it again should work fine, however!