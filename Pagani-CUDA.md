## Installation 

The Pagani implementation is independent of the other codes in this repository and has no dependencies with code on other directories.

To install with CMake, download the cudaPagani directory.
Set the environment variable PAGANI_DIR to the directory that contains the cudaPagani repository.

* "mkdir build"
* cd build
* cmake ../ -DPAGANI_DIR=${PAGANI_DIR} -DCMAKE_BUILD_TYPE="Release" -G Ninja