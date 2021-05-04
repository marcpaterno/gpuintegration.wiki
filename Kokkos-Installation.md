## Kokkos Install for kokkosPagani

Kokkos is build through Cmake and kokkosPagani links to the kokkos library.

* download kokkos at some directory of your choice
* mkdir kokkos_build
* cd kokkos_build
* cmake ../kokkos -DCMAKE_CXX_COMPILER=g++ -DKokkos_ENABLE_CUDA=ON -DKokkos_ARCH_VOLTA70=ON -DCMAKE_INSTALL_PREFIX="kokkos_library/installation/path"
* make install

## KokkosPagani utilizes the Kokkos Kernels library, which must also be built.

* download kokkos kernels at the same directory with Kokkos
* out of source build as in kokkos library
* cmake ../ "/path/to/kokkos-kernels/" -DCMAKE_CXX_COMPILER=g++ -DCMAKE_INSTALL_PREFIX="kokkos-kernels/installation/path" -DKokkos_ROOT="kokkos_library/installation/path"
* make install

Before Executing kokkosPagani make sure the following environmental variables are set
export  CUDA_LAUNCH_BLOCKING=1
export CUDA_MANAGED_FORCE_DEVICE_ALLOC=1

