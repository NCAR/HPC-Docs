<!-- DO NOT EDIT!! -->
<!-- This file is automatically created from "./utils/update_module_list.sh derecho" -->

## Derecho default module list
<!-- --8<-- [start:default] -->
```pre

-------------------------- Module Stack Environments --------------------------
   crayenv/23.05 (S)    ncarenv/23.09 (S)    ncarenv/25.10 (S,L,D)
   ncarenv/23.06 (S)    ncarenv/24.12 (S)

------------------------- Compilers and Core Software -------------------------
   apptainer/1.4.1                 intel/2025.3.2
   atp/3.15.6                      lcov/2.3.2
   cce/19.0.0                      libfabric/1.22.0       (L,D)
   cdo/2.5.2                       libfabric/2.3.0
   cmake/3.31.8                    linaro-forge/25.0.4
   cmor/3.8.0                      linaro-forge/25.1      (D)
   conda/latest                    madis/4.5
   cprnc/1.0.8                     matlab/R2024b
   cray-ccdb/5.0.6                 matlab/R2025b          (D)
   cray-dyninst/12.3.5             meson/1.8.5
   cray-mrnet/5.1.5                mkl/2025.2.0
   cray-stat/4.12.5                mkl/2025.3.1           (D)
   craype/2.7.34          (L)      nccmp/1.9.1.0
   cuda/12.9.0                     ncl/6.6.2
   cudnn/9.8.0.87-12               nco/5.3.4
   darshan-util/3.4.7              ncview/2.1.9
   ecflow/5.11.4                   ncvis/2022.08.28
   eigen/3.4.0                     neovim/0.11.3
   gcc/12.5.0                      nvhpc/25.9             (D)
   gcc/14.3.0             (D)      nvhpc/26.1
   gdb4hpc/4.16.4                  papi/7.2.0.1
   gh/2.74.2                       pcre/8.45
   gmt/6.5.0                       peak-memusage/3.0.1
   go/1.25.2                       perftools-base/25.03.0
   grads/2.2.3                     pixi/latest
   grib-util/1.5.0                 podman/5.5.1
   heaptrack/1.3.0                 sanitizers4hpc/1.1.5
   idl/9.2.0                       texlive/20250308
   intel-advisor/2025.3.0          uv/latest
   intel-vtune/2025.6.0            valgrind4hpc/2.13.5
   intel/2025.2.1         (L,D)    wgrib2/3.6.0

----------- Compiler-dependent Software - [intel-oneapi-compilers] ------------
   cray-libsci/25.03.0          ncarcompilers/1.1.0     (L)
   cray-mpich/8.1.32   (L,D)    ncarcompilers/1.2.0     (D)
   cray-mpich/9.0.0             netcdf/4.9.3            (L)
   eccodes/2.41.0               openmpi/5.0.9
   esmf/8.9.0                   parallelio-serial/2.6.6
   esmf/8.9.1          (D)      parallelio-serial/2.6.8 (D)
   fftw/3.3.10                  pfunit/4.14.0
   gdal/3.11.4                  proj/9.7.0
   geos/3.14.0                  spherepack/3.2
   hdf/4.2.15                   superlu/7.0.0
   hdf5/1.14.6         (L)      udunits/2.2.28
   mpi-serial/2.5.3

------- MPI-dependent Software - [intel-oneapi-compilers + cray-mpich] --------
   darshan-runtime/3.4.7             parallel-netcdf/1.14.1
   esmf-mpi/8.9.0                    parallelio/1.10.1
   esmf-mpi/8.9.1             (D)    parallelio/2.6.6-static
   fftw-mpi/3.3.10                   parallelio/2.6.6
   gptl/8.1.1                        parallelio/2.6.8-static
   hdf5-mpi/1.14.6                   parallelio/2.6.8        (D)
   netcdf-mpi/4.9.3                  superlu-dist/9.1.0
   osu-micro-benchmarks/7.5.1        superlu-dist/9.2.1      (D)

  Where:
   D:  Default Module
   L:  Module is loaded
   S:  Module is Sticky, requires --force to unload or purge

If the avail list is too long consider trying:

"module --default avail" or "ml -d av" to just list the default modules.
"module overview" or "ml ov" to display the number of modules for each name.

Use "module spider" to find all possible modules and extensions.
Use "module keyword key1 key2 ..." to search for all possible modules matching
any of the "keys".
```
<!-- --8<-- [end:default] -->

## Derecho complete module listing
<!-- --8<-- [start:complete] -->
```pre
----------------------------------------------------------------------------
The following is a list of the modules and extensions currently available:
----------------------------------------------------------------------------
  apptainer: apptainer/1.1.7, apptainer/1.1.9, apptainer/1.3.4, ...
  arm-forge: arm-forge/22.1.3
  atp: atp/3.14.18, atp/3.15.0, atp/3.15.1, atp/3.15.3, atp/3.15.6
  cce: cce/15.0.1, cce/16.0.1, cce/17.0.1, cce/19.0.0
  cdo: cdo/2.1.1, cdo/2.2.2, cdo/2.3.0, cdo/2.4.2, cdo/2.4.4, cdo/2.5.2
  chapel: chapel/2.0.0
  charliecloud: charliecloud/0.32, charliecloud/0.33, charliecloud/0.38
  cmake: cmake/3.26.3, cmake/3.26.6, cmake/3.31.8
  cmor: cmor/3.8.0
  conda: conda/latest
  cp2k: cp2k/2023.2
  cprnc: cprnc/1.0.8
  cray-ccdb: cray-ccdb/4.12.13, cray-ccdb/5.0.1, cray-ccdb/5.0.3, ...
  cray-dyninst: cray-dyninst/12.1.1, cray-dyninst/12.3.0, ...
  cray-libsci: cray-libsci/23.02.1.1, cray-libsci/23.09.1.1, ...
  cray-mpich: cray-mpich/8.1.25, cray-mpich/8.1.27, cray-mpich/8.1.29, ...
  cray-mrnet: cray-mrnet/5.0.4, cray-mrnet/5.1.1, cray-mrnet/5.1.2, ...
  cray-stat: cray-stat/4.11.13, cray-stat/4.12.1, cray-stat/4.12.2, ...
  crayenv: crayenv/23.05
  craype: craype/2.7.20, craype/2.7.23, craype/2.7.31, craype/2.7.34
  cuda: cuda/11.7.1, cuda/11.8.0, cuda/12.2.1, cuda/12.3.2, cuda/12.8.0, ...
  cudnn: cudnn/8.5.0.96-11.7, cudnn/8.7.0.84-11.8, cudnn/8.8.1.3-12, ...
  cutensor: cutensor/1.7.0.1
  darshan-runtime: darshan-runtime/3.4.2, darshan-runtime/3.4.4, ...
  darshan-util: darshan-util/3.4.2, darshan-util/3.4.4, darshan-util/3.4.6, ...
  eccodes: eccodes/2.25.0, eccodes/2.32.0, eccodes/2.34.0, eccodes/2.36.0, ...
  ecflow: ecflow/5.8.3, ecflow/5.11.4
  eigen: eigen/3.4.0
  esmf: esmf/8.4.2, esmf/8.5.0, esmf/8.6.0, esmf/8.6.1, esmf/8.7.0, ...
  esmf-mpi: esmf-mpi/8.9.0, esmf-mpi/8.9.1
  fftw: fftw/3.3.10
  fftw-mpi: fftw-mpi/3.3.10
  gcc: gcc/12.2.0, gcc/12.4.0, gcc/12.5.0, gcc/13.2.0, gcc/14.3.0
  gcc-toolchain: gcc-toolchain/12.2.0, gcc-toolchain/13.2.0, ...
  gdal: gdal/3.6.4, gdal/3.7.1, gdal/3.8.1, gdal/3.9.3, gdal/3.11.4
  gdb4hpc: gdb4hpc/4.14.7, gdb4hpc/4.15.1, gdb4hpc/4.16.1, gdb4hpc/4.16.4
  geos: geos/3.9.1, geos/3.12.1, geos/3.13.0, geos/3.14.0
  gh: gh/2.74.2
  gmt: gmt/6.4.0, gmt/6.5.0
  go: go/1.20.3, go/1.20.6, go/1.23.3, go/1.25.2
  googletest: googletest/1.12.1
  gptl: gptl/8.1.1
  grads: grads/2.2.1, grads/2.2.3
  grib-util: grib-util/1.2.4, grib-util/1.5.0
  h5z-zfp: h5z-zfp/1.1.1
  hdf: hdf/4.2.15
  hdf5: hdf5/1.12.2, hdf5/1.12.3, hdf5/1.14.3, hdf5/1.14.6
  hdf5-mpi: hdf5-mpi/1.12.2, hdf5-mpi/1.12.3, hdf5-mpi/1.14.3, ...
  heaptrack: heaptrack/1.3.0
  idl: idl/8.9.0, idl/9.0.0, idl/9.1.0, idl/9.2.0
  intel: intel/2023.0.0, intel/2023.2.1, intel/2024.0.2, intel/2024.2.1, ...
  intel-advisor: intel-advisor/2024.0.0, intel-advisor/2024.2.1, ...
  intel-classic: intel-classic/2023.0.0, intel-classic/2023.2.1
  intel-inspector: intel-inspector/2024.0.0, intel-inspector/2024.2.0
  intel-mpi: intel-mpi/2021.10.0
  intel-oneapi: intel-oneapi/2023.0.0, intel-oneapi/2023.2.1, ...
  intel-vtune: intel-vtune/2023.2.0, intel-vtune/2024.0.0, ...
  ioapi: ioapi/3.2
  json-c: json-c/0.16
  julia: julia/1.9.2, julia/1.10.2, julia/1.11.2
  kokkos: kokkos/4.2.01, kokkos/4.7.02
  lcov: lcov/2.0, lcov/2.3.2
  libemos: libemos/4.5.1
  libfabric: libfabric/1.15.2.0, libfabric/1.22.0, libfabric/2.1.0, ...
  libtorch: libtorch/2.1.2, libtorch/2.2.1
  linaro-forge: linaro-forge/23.0, linaro-forge/23.1, linaro-forge/24.0.4, ...
  madis: madis/4.5
  matlab: matlab/R2023a, matlab/R2024a, matlab/R2024b, matlab/R2025b
  meson: meson/1.8.5
  mkl: mkl/2023.0.0, mkl/2023.2.0, mkl/2024.0.0, mkl/2024.2.1, mkl/2024.2.2, ...
  mpi-serial: mpi-serial/2.3.0, mpi-serial/2.5.0, mpi-serial/2.5.3
  mpifileutils: mpifileutils/0.11.1, mpifileutils/0.12
  musica: musica/0.10.1
  mvapich: mvapich/3.0-cpu, mvapich/3.0-cuda
  ncarcompilers: ncarcompilers/1.0.0, ncarcompilers/1.1.0, ...
  ncarenv: ncarenv/23.06, ncarenv/23.09, ncarenv/24.12, ncarenv/25.10
  nccmp: nccmp/1.9.0.1, nccmp/1.9.1.0
  ncl: ncl/6.6.2
  nco: nco/5.1.4, nco/5.1.6, nco/5.1.9, nco/5.2.4, nco/5.3.1, nco/5.3.4
  ncview: ncview/2.1.8, ncview/2.1.9
  ncvis: ncvis/2022.08.28
  neovim: neovim/0.9.4, neovim/0.10.0, neovim/0.11.3
  netcdf: netcdf/4.9.2, netcdf/4.9.3
  netcdf-mpi: netcdf-mpi/4.9.2, netcdf-mpi/4.9.3
  node-js: node-js/18.12.1
  npm: npm/9.3.1
  nvhpc: nvhpc/21.3, nvhpc/23.1, nvhpc/23.5, nvhpc/23.7, nvhpc/24.1, ...
  openblas: openblas/0.3.23, openblas/0.3.25, openblas/0.3.28, ...
  opencoarrays: opencoarrays/2.10.1, opencoarrays/2.10.2
  openmpi: openmpi/main, openmpi/5.0.0, openmpi/5.0.5, openmpi/5.0.7, ...
  osu-micro-benchmarks: osu-micro-benchmarks/7.1-1, ...
  papi: papi/7.0.0.1, papi/7.0.1.1, papi/7.1.0.1, papi/7.2.0.1
  parallel-netcdf: parallel-netcdf/1.12.3, parallel-netcdf/1.14.0, ...
  parallelio: parallelio/1.10.1, parallelio/2.5.10, parallelio/2.6.0, ...
  parallelio-serial: parallelio-serial/2.6.6, parallelio-serial/2.6.8
  pcre: pcre/8.45
  peak-memusage: peak-memusage/3.0.1
  perftools: perftools
  perftools-base: perftools-base/23.03.0, perftools-base/23.09.0, ...
  perftools-lite: perftools-lite
  perftools-lite-events: perftools-lite-events
  perftools-lite-gpu: perftools-lite-gpu
  perftools-lite-hbm: perftools-lite-hbm
  perftools-lite-loops: perftools-lite-loops
  perftools-preload: perftools-preload
  perl: perl/5.36.0, perl/5.38.0
  pfunit: pfunit/4.14.0
  pixi: pixi/latest
  podman: podman/4.3.1, podman/4.5.1, podman/5.5.1
  proj: proj/8.2.1, proj/9.2.1, proj/9.4.1, proj/9.7.0
  rstudio: rstudio/2023.09.0, rstudio/2024.12.0
  sanitizers4hpc: sanitizers4hpc/1.0.4, sanitizers4hpc/1.1.1, ...
  spherepack: spherepack/3.2
  superlu: superlu/5.3.0, superlu/6.0.0, superlu/7.0.0
  superlu-dist: superlu-dist/8.1.2, superlu-dist/8.2.1, superlu-dist/9.1.0, ...
  texlive: texlive/20220321, texlive/20240312, texlive/20250308
  udunits: udunits/2.2.28
  uv: uv/latest
  valgrind4hpc: valgrind4hpc/2.12.11, valgrind4hpc/2.13.1, ...
  vasp: vasp/5.3.5
  vtune: vtune/2023.0.0
  wgrib2: wgrib2/3.1.1, wgrib2/3.6.0
----------------------------------------------------------------------------
To learn more about a package execute:
   $ module spider Foo
where "Foo" is the name of a module.
To find detailed information about a particular package you
must specify the version if there is more than one version:
   $ module spider Foo/11.1
----------------------------------------------------------------------------
```
<!-- --8<-- [end:complete] -->
