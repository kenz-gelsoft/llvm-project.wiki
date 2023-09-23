Install prerequisite
```
pkgman install cmake llvm17_clang ninja python3.11
```

Debug build
```
mkdir dbg
cd dbg

cmake \
-DLLDB_TEST_COMPILER=clang \
-DCMAKE_BUILD_TYPE=Debug \
-DCMAKE_SKIP_RPATH=YES \
-DLLVM_ENABLE_RTTI=ON \
-DLLVM_LINK_LLVM_DYLIB=YES \
-DLIBUNWIND_ENABLE_STATIC=OFF \
-DLLDB_ENABLE_PYTHON=OFF \
-G Ninja \
-DLLVM_ENABLE_PROJECTS='clang;lldb' \
../llvm

ninja -j 4 lldb lldb-server
```