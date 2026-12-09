# Training session to set up MESH for the Bow River at Calgary catchment
![Bow River at Calgary Catchment](./0-prerequisites/img/calgary.png)

# Library requirements
## General
Certain libraries and binary executables are necessary to run the
workflows in this repository. Below necessary libraries for general usage
are mentioned:
```console
1. CDO (Climate Data Operators >=v2.2.1),
2. ecCodes (>=v2.25.0),
3. Expat XML parser (>=v2.4.1),
4. GDAL (>=3.5.1),
5. GEOS (>=3.10.2),
6. HDF5 (>=1.10.6),
7. JasPer (>=2.0.16),
8. libaec (>=1.0.6),
9. libfabric (>=1.10.1),
10. libffi (>=3.3),
11. libgeotiff (>=1.7.1),
12. librttopo (>=1.1.0),
13. libspatialindex (>=1.8.5),
14. libspatilite (>=5.0.1),
15. netcdf-fortran (>=4.5.2),
16. netcdf (>=4.7.4),
17. postgresql (>=12.4),
18. proj (>=9.0.1),
19. python (>=3.10.2),
20. sqlite (>=3.38.5),
21. udunits (>=2.2.28)
```
Each of the above libraries and binaries may need further dependencies. It
is up to the user to assure all requirements are satisfied. Most GNU/Linux
distributions should be able to offer all the libraries above through
their remote package repositories. If not, it is recommended to compile
and store them for future reference.

## DRAC Fir HPC
The training environment uses the `StdEnv/2026` stack. Build the `scimods`
collection once from a clean shell:
```console
module --force purge
module load StdEnv/2026
module load \
  CCconfig \
  gentoo/2026 \
  gcc/15.3.0 \
  hwloc/2.14.0 \
  ucx/1.22.0 \
  libfabric/2.6.0 \
  pmix/6.1.0 \
  prrte/4.1.0 \
  ucc/1.8.0 \
  openmpi/5.0.10 \
  flexiblas/3.5.0 \
  aocl-blas/5.3 \
  aocl-lapack/5.3 \
  StdEnv/2026 \
  python/3.14.7 \
  scipy-stack/2026b \
  mpi4py/4.1.2 \
  ipykernel/2026b \
  ipython-kernel/3.14 \
  flexiblascore/.3.5.0 \
  r/4.6.1 \
  code-server/4.141.1 \
  calibre/9.17.0 \
  java/25.0.5 \
  rust/1.98.1 \
  perl/5.44.0 \
  hdf5/2.2.0 \
  netcdf/4.10.1 \
  geos/3.14.1 \
  proj/9.9.0 \
  hdf/4.4.0 \
  qhull/2020.2 \
  postgresql/18.6 \
  librttopo/1.1.0 \
  libspatialite/5.1.0 \
  gdal/3.13.3 \
  libspatialindex/2.1.0 \
  nco/5.4.1 \
  arrow/26.0.0 \
  udunits/2.2.28 \
  libdap/3.21.1 \
  fftw/3.3.11 \
  gsl/2.8 \
  boost/1.92.0 \
  eigen/5.0.1 \
  arpack-ng/3.9.1 \
  yaxt/0.12.2.1 \
  armadillo/15.6.0 \
  cfitsio/4.7.0 \
  brunsli/0.1 \
  freexl/2.0.0 \
  lerc/4.2.0 \
  libaec/1.1.7 \
  libgeotiff/1.7.4 \
  jasper/4.2.9 \
  antlr/2.7.7 \
  assimp/6.0.5 \
  qt/6.12.0 \
  libreqda/1.2.1 \
  openrefine/3.10.1 \
  cdo/2.6.6 \
  eccodes/2.50.2 \
  netcdf-fortran/4.6.4
module save scimods
```

## Restoring the collection
Once the collection has been saved, restore it in later sessions with:
```console
module restore scimods
```
> [!NOTE]
> The `scimods` collection is per-user. Re-running the build command above
> replaces any existing collection with the same name. These modules are
> necessary for the Python environment to run smoothly (see below).

# Python requirements
## General
The following list of Python packages are required to run much of the
workflows in this repository. The [requirements_fir.txt](./0-prerequisites/requirements_fir.txt)
file describes the packages necessary to run the workflows.

> [!NOTE]
> `requirements_fir.txt` is still pinned to the previous `StdEnv/2023`
> environment and will be updated separately for the `StdEnv/2026`
> stack (`python/3.14.7`).

To download this repository on the `$HOME` directory:
```console
git clone https://github.com/kasra-keshavarz/maf-training.git $HOME/github-repos/maf
```

> [!NOTE]
> Due to the way JupyterLab is configured on Fir, we have to
> briefly switch to a **login node** to configure a Python
> virtual environment. This added step is feasible with the
> prompt below. Please note that you will need your 
> Digital Research Alliance of Canada's password and your
> Multi-Factor Authentication (e.g., Duo Mobile) to login.

In order to switch to a login node on Fir, you can `ssh` directly
to such node:
```console
ssh login1
```

> [!TIP]
> If you have previously attempted making the same virtual environment
> and would like a fresh start, make sure you delete the previous
> one entirely and start from scratch. If you would like to delete
> the previous environment, run `rm -r $HOME/virtual-envs/scienv/`.
> You may also remove the associated Jupyter kernel with
> `jupyter kernelspec remove scienv` command.

After switching to a login node, we can proceed with configuring
our virtual environment.

You may create Python virtual environments (after assuring all
the modules are loaded) on HPCs, to isolate the environment
to execute the workflows. On HPCs, typically, it is recommended to use
your `$HOME` directory, so a path like the following is recommended:
```console
python -m venv $HOME/virtual-envs/scienv
```

After creating the virtual environment, you can activate the environment
with:
```console
source $HOME/virtual-envs/scienv/bin/activate
```
And your shell prompt, should look like this:
```console
(scienv) foo@bar: ~$ # this is how your HPC will look
```

After the activation of the virtual environment, you may install any
Python package within the environment. To install those we need for
the modelling workflows:
```console
pip install -r $HOME/github-repos/maf/0-prerequisites/requirements_fir.txt
```

Once the `scienv` is ready, you may add the virtual environment
to the Jupyter Lab as a kernel using the following command:
```console
python -m ipykernel install --name "scienv" --user
```

Once added as a kernel, you should your virtual environment within your
Jupyter sessions.
![Virtual environment within a Jupyter Session](./0-prerequisites/img/jupyter-venv.png)

Last edited: December 9, 2026
