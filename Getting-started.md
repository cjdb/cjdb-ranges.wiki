## Prerequisites

* The latest build of [clang-concepts] or GCC 8
  * If you wish to enable clang-tidy, you'll need to ensure that you have a clang-concepts-friendly build of clang-tidy.
* CMake >=3.12
* Conan >=1.9

You can alternatively use this [Docker] image to install all of the prerequisites in one go. Note that the path to the root of the clang-concepts directory is `/opt/clang-concepts`.

## Configuration

Run the following:

```bash
export CJDB_COMPILER=clang # replace with gcc if you want to use gcc
export CJDB_BUILD_TYPE=Release # replace with Debug if you'd like a Debug build

cd clang-concepts-ranges
mkdir -p build/${CJDB_COMPILER}/${CJDB_BUILD_TYPE}
cd build/${CJDB_COMPILER}/${CJDB_BUILD_TYPE}
conan config install ../../../conan
conan install ../../.. --profile=${CJDB_COMPILER} --settings build_type=${CJDB_BUILD_TYPE} --build missing
conan build ../../.. --configure
```

If you are using GCC, you will also need to run the following:

```bash
cmake -DCMAKE_CXX_FLAGS='-Dconcept="concept bool"'
```

If you'd like to enable clang-tidy:

```bash
export PATH=<path-to-clang-concepts>/bin
cmake -DCJDB_ENABLE_CLANG_TIDY=On -DCMAKE_PREFIX_PATH=<path-to-clang-concepts>
```

If you'd like to enable auditing contracts (warning: potentially slow):

```bash
cmake -DCJDB_AUDIT_CONTRACTS=On
```

## Building

```bash
conan build ../../.. --build
```

## Testing

```bash
conan build ../../.. --test
```

## Installation

Installation is not yet supported.

[clang-concepts]: https://github.com/saarraz/clang-concepts
[Docker]: https://hub.docker.com/r/cjdb/clang-concepts/