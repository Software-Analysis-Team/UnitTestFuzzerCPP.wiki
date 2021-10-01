В основном можно двигаться по [мануалу](https://clang.llvm.org/docs/LibASTMatchersTutorial.html). 

Сецифику опишу ниже:

1. В нулевом шаге нужно запускать не ./bootstrap.py, а ./configure.py --bootstrap
2. Cmake нужно клонить из репозитория https://github.com/Kitware/CMake.
3. Вместо строки `cmake -G Ninja ../llvm -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DLLVM_BUILD_TESTS=ON` нужно писать `cmake -G Ninja ../llvm -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra" -DLLVM_BUILD_TESTS=OFF -DLLVM_INCLUDE_TESTS=OFF -DLLVM_TARGETS_TO_BUILD="X86"` 
3.5. Добавить swap память
4. При запуске ninja, нужно ограничивать его аппетиты опциями -l n, а также количество одновременно запускаемых задач с помощью -j n



