<!-- DO NOT EDIT!! -->
<!-- This file is automatically created from "./utils/update_module_list.sh casper" -->

## Casper default module environment
<!-- --8<-- [start:default] -->
```pre

-------------------------- Module Stack Environments --------------------------
   ncarenv/23.10 (S)    ncarenv/25.10-rocm (S)
   ncarenv/24.12 (S)    ncarenv/25.10      (S,L,D)

------------------------- Compilers and Core Software -------------------------
   apptainer/1.4.1               lrose-core/20250811
   cdo/2.5.2                     madis/4.5
   charliecloud/0.40             matlab/R2024b
   cmake/3.31.8                  matlab/R2025b       (D)
   conda/latest                  meson/1.8.5
   cuda/12.9.0            (L)    nccmp/1.9.1.0
   cudnn/9.8.0.87-12             ncl/6.6.2
   darshan-util/3.4.7            nco/5.3.4
   doxygen/1.14.0                ncview/2.1.9
   ecflow/5.11.4                 ncvis/2022.08.28
   eigen/3.4.0                   neovim/0.11.3
   ferret/7.6.0                  nvhpc/25.9          (D)
   gcc/12.5.0                    nvhpc/26.1
   gcc/14.3.0             (D)    nvtop/3.2.0
   gh/2.74.2                     octave/9.4.0
   gmt/6.5.0                     paraview/5.13.3
   go/1.25.2                     pcre/8.45
   grads/2.2.3                   peak-memusage/3.0.1
   grib-util/1.5.0               pixi/latest
   gsl/2.8                       podman/4.5.1
   idl/9.2.0                     podman/5.5.1        (D)
   intel-advisor/2025.3.0        rstudio/2024.12.0
   intel-advisor/2025.4.1 (D)    texlive/20250308
   intel-vtune/2025.6.0          ucx/1.19.0          (L)
   intel-vtune/2025.8.1   (D)    uv/latest
   intel/2025.2.1         (L)    vapor/3.10.1
   intel/2025.3.2         (D)    visit/3.4.1
   linaro-forge/25.0.4           wgrib2/3.6.0
   linaro-forge/25.1      (D)

----------- Compiler-dependent Software - [intel-oneapi-compilers] ------------
   eccodes/2.41.0        mpi-serial/2.5.3
   esmf/8.9.0            ncarcompilers/1.1.0     (L)
   esmf/8.9.1     (D)    netcdf/4.9.3            (L)
   fftw/3.3.10           openmpi/5.0.8           (L)
   gdal/3.11.4           parallelio-serial/2.6.6
   geos/3.14.0           parallelio-serial/2.6.8 (D)
   hdf/4.2.15            proj/9.7.0
   hdf5/1.14.6    (L)    udunits/2.2.28
   mkl/2025.2.0

--------- MPI-dependent Software - [intel-oneapi-compilers + openmpi] ---------
   adios2/2.10.2                netcdf-mpi/4.9.3
   darshan-runtime/3.4.7        osu-micro-benchmarks/7.5.1
   esmf-mpi/8.9.0               parallel-netcdf/1.14.1
   esmf-mpi/8.9.1        (D)    parallelio/2.6.6           (D)
   fftw-mpi/3.3.10              parallelio/2.6.8
   hdf5-mpi/1.14.6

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

## Casper complete module listing
<!-- --8<-- [start:complete] -->
```pre
----------------------------------------------------------------------------
The following is a list of the modules and extensions currently available:
----------------------------------------------------------------------------
  adios2: adios2/2.9.1, adios2/2.9.2, adios2/2.10.2
  apptainer: apptainer/1.1.9, apptainer/1.3.4, apptainer/1.4.1
  cdo: cdo/2.2.2, cdo/2.3.0, cdo/2.4.4, cdo/2.5.2
  charliecloud: charliecloud/0.33, charliecloud/0.38, charliecloud/0.40
  clang: clang/16.0.6
  cmake: cmake/3.26.3, cmake/3.26.6, cmake/3.31.0, cmake/3.31.8
  cmor: cmor/3.8.0
  conda: conda/latest
  cuda: cuda/11.8.0, cuda/12.2.1, cuda/12.3.2, cuda/12.8.0, cuda/12.9.0
  cudnn: cudnn/8.7.0.84-11.8, cudnn/8.9.7.29-12, cudnn/9.2.0.82-12, ...
  darshan-runtime: darshan-runtime/3.4.2, darshan-runtime/3.4.4, ...
  darshan-util: darshan-util/3.4.2, darshan-util/3.4.4, darshan-util/3.4.6, ...
  doxygen: doxygen/1.8.20, doxygen/1.12.0, doxygen/1.14.0
  eccodes: eccodes/2.25.0, eccodes/2.32.0, eccodes/2.34.0, eccodes/2.36.0, ...
  ecflow: ecflow/5.11.4
  eigen: eigen/3.4.0
  esmf: esmf/8.5.0, esmf/8.6.0, esmf/8.7.0, esmf/8.8.0, esmf/8.8.1, ...
  esmf-mpi: esmf-mpi/8.9.0, esmf-mpi/8.9.1
  ferret: ferret/7.6.0
  fftw: fftw/3.3.10
  fftw-mpi: fftw-mpi/3.3.10
  gcc: gcc/12.2.0, gcc/12.4.0, gcc/12.5.0, gcc/13.2.0, gcc/14.3.0
  gcc-toolchain: gcc-toolchain/7.5.0, gcc-toolchain/12.2.0, ...
  gdal: gdal/3.7.1, gdal/3.8.1, gdal/3.9.3, gdal/3.11.4
  geos: geos/3.9.1, geos/3.12.1, geos/3.13.0, geos/3.14.0
  gh: gh/2.74.2
  gmt: gmt/6.4.0, gmt/6.5.0
  go: go/1.20.6, go/1.23.3, go/1.25.2
  googletest: googletest/1.14.0
  grads: grads/2.2.3
  grib-util: grib-util/1.2.4, grib-util/1.5.0
  gsl: gsl/2.7.1, gsl/2.8
  h5z-zfp: h5z-zfp/1.1.1
  hdf: hdf/4.2.15
  hdf5: hdf5/1.12.2, hdf5/1.12.3, hdf5/1.14.3, hdf5/1.14.6
  hdf5-mpi: hdf5-mpi/1.12.2, hdf5-mpi/1.12.3, hdf5-mpi/1.14.3, ...
  heaptrack: heaptrack/1.3.0
  idl: idl/8.9.0, idl/9.0.0, idl/9.1.0, idl/9.2.0
  intel: intel/2023.2.1, intel/2024.0.2, intel/2024.2.1, intel/2025.0.3, ...
  intel-advisor: intel-advisor/2024.0.0, intel-advisor/2025.0.0, ...
  intel-classic: intel-classic/2023.2.1
  intel-inspector: intel-inspector/2024.0.0
  intel-oneapi: intel-oneapi/2023.2.1, intel-oneapi/2024.0.2, ...
  intel-vtune: intel-vtune/2023.2.0, intel-vtune/2024.0.0, ...
  julia: julia/1.9.2, julia/1.10.2, julia/1.10.5, julia/1.11.2
  lcov: lcov/2.3.2
  linaro-forge: linaro-forge/23.0, linaro-forge/23.1, linaro-forge/24.0.4, ...
  lrose-core: lrose-core/20250105, lrose-core/20250811
  madis: madis/4.5
  matlab: matlab/R2023a, matlab/R2024a, matlab/R2024b, matlab/R2025b
  meson: meson/1.8.5
  mkl: mkl/2023.2.0, mkl/2024.0.0, mkl/2024.2.1, mkl/2024.2.2, mkl/2025.0.1, ...
  mpi-serial: mpi-serial/2.3.0, mpi-serial/2.5.0, mpi-serial/2.5.3
  mpifileutils: mpifileutils/0.11.1, mpifileutils/0.12
  ncarcompilers: ncarcompilers/1.0.0, ncarcompilers/1.1.0
  ncarenv: ncarenv/23.10, ncarenv/24.12, ncarenv/25.10-rocm, ncarenv/25.10
  nccmp: nccmp/1.9.1.0
  ncl: ncl/6.6.2
  nco: nco/4.8.1, nco/5.1.6, nco/5.1.9, nco/5.2.4, nco/5.3.1, nco/5.3.4
  ncview: ncview/2.1.9
  ncvis: ncvis/2022.08.28
  neovim: neovim/0.9.4, neovim/0.10.0, neovim/0.11.3
  netcdf: netcdf/4.9.2, netcdf/4.9.3
  netcdf-cxx: netcdf-cxx/4.2
  netcdf-cxx-legacy: netcdf-cxx-legacy/4.2
  netcdf-mpi: netcdf-mpi/4.9.2, netcdf-mpi/4.9.3
  nvhpc: nvhpc/23.7, nvhpc/24.1, nvhpc/24.7, nvhpc/24.11, nvhpc/25.1, ...
  nvtop: nvtop/3.0.1, nvtop/3.2.0
  octave: octave/8.2.0, octave/9.1.0, octave/9.4.0
  openblas: openblas/0.3.23, openblas/0.3.25, openblas/0.3.28, ...
  openmpi: openmpi/4.1.6, openmpi/5.0.0, openmpi/5.0.6, openmpi/5.0.7, ...
  osu-micro-benchmarks: osu-micro-benchmarks/7.2, osu-micro-benchmarks/7.3, ...
  parallel-netcdf: parallel-netcdf/1.12.3, parallel-netcdf/1.14.0, ...
  parallelio: parallelio/2.6.2, parallelio/2.6.3, parallelio/2.6.4, ...
  parallelio-serial: parallelio-serial/2.6.6, parallelio-serial/2.6.8
  paraview: paraview/5.11.1, paraview/5.13.1, paraview/5.13.3
  pcre: pcre/8.45
  peak-memusage: peak-memusage/3.0.1
  perl: perl/5.38.0
  pixi: pixi/latest
  pocl: pocl/3.0
  podman: podman/4.5.1, podman/5.5.1
  proj: proj/8.2.1, proj/9.2.1, proj/9.7.0
  rocm: rocm/6.4.3
  rstudio: rstudio/2023.09.0, rstudio/2024.12.0
  texlive: texlive/20220321, texlive/20240312, texlive/20250308
  ucx: ucx/1.14.1, ucx/1.17.0-debug, ucx/1.17.0, ucx/1.19.0
  udunits: udunits/2.2.28
  uv: uv/latest
  vapor: vapor/3.9.0, vapor/3.9.1, vapor/3.9.2, vapor/3.9.3, vapor/3.10.0, ...
  vexcl: vexcl/1.4.3
  visit: visit/3.3.3, visit/3.4.1-old, visit/3.4.1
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
