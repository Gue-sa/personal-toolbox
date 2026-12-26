# Commands : AFL++

## Compiling

### Autotools

```shell
CC=afl-clang-fast CXX=afl-clang-fast++ ./configure --prefix="<absolute path to installation dir>"
make
make install
```

### CMake

```shell
cmake -B build \
  -DCMAKE_C_COMPILER=afl-clang-fast \
  -DCMAKE_CXX_COMPILER=afl-clang-fast++ \
  -DCMAKE_INSTALL_PREFIX="<absolute path to installation dir>"
cmake --build build
cmake --install build
```

## Minimizing seed corpus

```shell
afl-cmin -i <path to seed corpus> -o <path to minimized seed corpus> -- <path to target program> @@
```

## Fuzzing

```shell
echo core | sudo tee /proc/sys/kernel/core_pattern
afl-fuzz -i <path to seed corpus> -o <output dir> -- <path to target program> @@
```