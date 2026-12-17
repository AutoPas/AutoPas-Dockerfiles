# AutoPas-Dockerfiles
This repository provides a variety of Dockerfiles for the [AutoPas](https://github.com/AutoPas/AutoPas) library.
They are sorted in directories according to the task they are meant to fulfill:

Prebuild docker-images can be found at https://hub.docker.com/r/autopas/

## buildenv
Files in the buildenv directory are meant to build AutoPas.
You can build AutoPas without installing any dependencies simply by using the generated images.

The generated images are used by Jenkins to test the AutoPas library.

### base
This file builds `autopas/build-base`, which the archer, clang, code-coverage, doxygen, and gcc images build on. It is based on Ubuntu 24.04 and contains:
* build-essential (gcc, g++, make)
* ccache
* cmake
* ninja
* git, gdb, vim, wget, ssh, gnupg, and ca-certificates
* python3-dev and python3-pip
* the Python packages of AutoPas' python-based tuning random forest model: numpy, scipy, pandas, scikit-learn, joblib, threadpoolctl, python-dateutil, and six
* the AutoPas dependencies Eigen3, yaml-cpp, and spdlog, so that their bundled versions are not needed
* libsqlite3-dev (for AutoPas' `tuningLogToSQL` tool)

### archer
This file is used to check OpenMP data races. It uses the [archer data race detection tool](https://github.com/llvm/llvm-project/tree/master/openmp/tools/archer/). The file includes:
* make
* ccache
* cmake
* ninja
* clang
* python3-dev
* llvm openmp library (v10) with bundled archer - it is automatically loaded when clang is used as compiler.

**Important**: `export TSAN_OPTIONS="ignore_noninstrumented_modules=1"` is recommended for archer.

### clang
This file is used to build the AutoPas library using clang. It contains:
* make
* ccache
* cmake
* ninja
* clang
* libomp
* clang-format
* python3-dev

### code-coverage

This used to be a container for the coverage target but is not used anymore. The coverage target can now be built with the GCC container.

### cuda
This file is used to build the AutoPas library using cuda. It contains:
* make
* cmake
* ninja
* cuda v10.0

### doxygen
This file is used to build the doxygen documentation. It includes:
* make
* cmake
* doxygen
* graphviz
* python3-dev

### gcc
This file is used to build the AutoPas library using gcc. It contains:
* gcc
* make
* cmake
* ninja
* mpich
* ccache
* lcov
* python3-dev

## other uses
Many of the provided Doxygen images / Doxyfiles can be used to build other things. Feel free to grab them and use them for your own purposes.
