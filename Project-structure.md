The project is broken down as such:

```
root
  ├ benchmarks
  ├ cmake
  ├ conan
  |   └ profiles
  ├ include
  |   └ cjdb
  |       └ detail
  |           ├ concepts
  |           |    ├ core
  |           |    ├ comparison
  |           |    ├ object
  |           |    └ callable
  |           ├ functional
  |           └ type_traits
  └ test
      ├ concepts
      ├ functional
      └ type_traits
```

Note that each subdirectory under `include/cjdb/detail` corresponds to a subdirectory under `tests`, so only the top-level subdirectories are repeated for brevity. 

Each subsection in the latest Working Paper has its own header, so even small concepts such as `Same` and `Regular` are in their own headers (`same.hpp` and `regular.hpp`, respectively). All headers directly in `include/cjdb` correspond to a C++ header (e.g. `include/cjdb/concepts.hpp` corresponds to `<concepts>` and should be included like so:

```cpp
#include "cjdb/concepts.hpp"
```

All _headers_ have their own tests, even if there's commonality between them. This is an important note: the tests for `cjdb::ranges::swap` are in `test/concepts/core/swappable.cpp`, because that is where the CPO resides.