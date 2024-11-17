## CMake options

### BUILD_LIBS
Default: ON

With this option, you can specify whether to build the library. If you use TLFloat as a submodule, you can install the library without building it to reduce build time.

### BUILD_TESTS
Default: ON

With this option, you can specify whether to build the testers.

### BUILD_UTILS
Default: ON

With this option, you can specify whether to build the utilities.

### BUILD_BENCH
Default: OFF

With this option, you can specify whether to build the benchmarking tools.

### BUILD_INTSQRT
Default: OFF

When this option is turned on, sqrt is computed with integer operations. On most architectures, the default setting is faster. On CPUs without FPUs, integer computation may be faster. It may also be better to turn this option ON if the sqrt function in the standard library is unreliable.


## Build methods

### Building with additional compiler options

For example, to build with the "-march=native" option, do the following.

```
CC=gcc-12 CXX=g++-12 CFLAGS="-march=native" CXXFLAGS="-march=native" cmake ..
```

### Building with clang with LTO enabled

```
CXX=clang++-19 CC=clang-19 cmake .. -DENABLE_INLINING=True -DENABLE_LTO=True -DCMAKE_CXX_COMPILER_AR=/usr/bin/llvm-ar-19 -DCMAKE_CXX_COMPILER_RANLIB=/usr/bin/llvm-ranlib-19
```

