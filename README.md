# Modelling the Hydrology of the Karnali Basin, Nepal
![Nepal and its major rivers](./0-prerequisites/img/nepal-hydrology.jpg)

*Nepal and its major rivers. Basemap: NASA/MODIS (October 2002, public
domain); rivers: HydroRIVERS; borders: Natural Earth.*

This training focuses on the Karnali basin in western Nepal. The geofabric
contains 348 sub-basins and covers about 44,100 km².

# Getting started
Due to the way JupyterLab is configured on Fir, the Python virtual
environment has to be set up from a **login node**. Before doing anything
else, connect to one:
```console
ssh login1
```
> [!NOTE]
> You will need your Digital Research Alliance of Canada's password and
> Multi-Factor Authentication (e.g., Duo Mobile) to log in. All following
> commands should be run from this login-node session.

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
  CCconfig gentoo/2026 gcc/15.3.0 hwloc/2.14.0 \
  ucx/1.22.0 libfabric/2.6.0 pmix/6.1.0 prrte/4.1.0 \
  ucc/1.8.0 openmpi/5.0.10 flexiblas/3.5.0 aocl-blas/5.3 \
  aocl-lapack/5.3 StdEnv/2026 python/3.14.7 scipy-stack/2026b \
  mpi4py/4.1.2 ipykernel/2026b ipython-kernel/3.14 flexiblascore/.3.5.0 \
  r/4.6.1 code-server/4.141.1 calibre/9.17.0 java/25.0.5 \
  rust/1.98.1 perl/5.44.0 hdf5/2.2.0 netcdf/4.10.1 \
  geos/3.14.1 proj/9.9.0 hdf/4.4.0 qhull/2020.2 \
  postgresql/18.6 librttopo/1.1.0 libspatialite/5.1.0 gdal/3.13.3 \
  libspatialindex/2.1.0 nco/5.4.1 arrow/26.0.0 udunits/2.2.28 \
  libdap/3.21.1 fftw/3.3.11 gsl/2.8 boost/1.92.0 \
  eigen/5.0.1 arpack-ng/3.9.1 yaxt/0.12.2.1 armadillo/15.6.0 \
  cfitsio/4.7.0 brunsli/0.1 freexl/2.0.0 lerc/4.2.0 \
  libaec/1.1.7 libgeotiff/1.7.4 jasper/4.2.9 antlr/2.7.7 \
  assimp/6.0.5 qt/6.12.0 libreqda/1.2.1 openrefine/3.10.1 \
  cdo/2.6.6 eccodes/2.50.2 netcdf-fortran/4.6.4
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
The [requirements_fir.txt](./0-prerequisites/requirements_fir.txt) file is
an exact lock of the packages installed inside the virtual environment,
including EASYMORE, Hydrant, and MeshFlow from pinned Git commits. The
binary packages from the `scimods` collection (NumPy, SciPy, GDAL, netCDF4,
MPI, etc.) are provided by the modules and are not duplicated in the lock.

> [!NOTE]
> The `scienv` environment must be created with `--system-site-packages`
> after loading the `scimods` collection. The lock file is installed with
> `--no-deps`; this is intentional and reproduces the exact venv layer.

To download this repository on the `$HOME` directory:
```console
git clone https://github.com/kasra-keshavarz/maf-training.git $HOME/github-repos/maf-training
```

> [!TIP]
> If you have previously attempted making the same virtual environment
> and would like a fresh start, move or delete the previous one. For
> example, run `mv $HOME/virtual-envs/scienv $HOME/virtual-envs/scienv.backup`.
> You may also remove the associated Jupyter kernel with
> `jupyter kernelspec remove scienv` command.

From the login-node session, load the module collection and create the
virtual environment. The `--system-site-packages` flag is required so the
binary packages provided by the modules are visible inside the environment:
```console
python -m venv --system-site-packages $HOME/virtual-envs/scienv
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

After activating the virtual environment, install the locked Python
packages, including EASYMORE, Hydrant, and MeshFlow, for the venv layer:
```console
pip install --no-deps -r $HOME/github-repos/maf-training/0-prerequisites/requirements_fir.txt
```
The `--no-deps` flag is intentional: the lock file is complete, and the
module collection provides the remaining binary dependencies.

> [!NOTE]
> EASYMORE is installed from its upstream Git repository, which includes a
> large `examples/data` directory (~300 MB). Pip downloads the complete
> repository, so this step transfers more data than the EASYMORE package
> itself.

> [!NOTE]
> `pip check` may report that `easymore` requires `datetime`. This is a
> metadata error in EASYMORE: the code uses Python's standard-library
> `datetime` module, so the warning is safe to ignore.

Once `scienv` is ready, register it as a Jupyter kernel:
```console
python -m ipykernel install --user --name scienv --display-name "Python (scienv)"
```

Once added as a kernel, you can select your virtual environment within your
Jupyter sessions.
![Virtual environment within a Jupyter Session](./0-prerequisites/img/jupyter-venv.png)

# Showing the collection in JupyterLab
The Lmod addon in JupyterLab caches the list of saved collections in the
Jupyter server process. If `scimods` was saved after JupyterLab started, the
collection exists but may not appear in the addon's list of collections.
Before leaving the login node, `module savelist` should list `scimods`; if it
does not, re-run the save step above.

Once the kernel has been registered, close the terminal session in which the
Jupyter kernel was installed (the `login1` session). Then open a new terminal
in JupyterLab; this terminal runs on the compute node, not on the login node.
From that new terminal, run:
```console
runtime="${JUPYTER_RUNTIME_DIR:-$HOME/.local/share/jupyter/runtime}"
prefix="${JUPYTERHUB_SERVICE_PREFIX:-/user/$USER/}"
f=$(ls -t "$runtime"/jpserver-*.json | head -1)
port=$(python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["port"])' "$f")
token=$(python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["token"])' "$f")
curl -sS -X POST \
  -H "Authorization: token $token" \
  -H "Content-Type: application/json" \
  -d '{"name":".."}' \
  "http://localhost:${port}${prefix%/}/module/collections"
```
> [!NOTE]
> The command sends `..` as the collection name on purpose. Lmod rejects
> names containing a dot, so no collection is created or overwritten. The
> request only clears the addon's cached list; the Lmod warning it prints is
> expected.

Reload the JupyterLab page, or close and reopen the Lmod addon panel.
`scimods` will now appear in the list of collections.

# Training workflow

The repository is organized as a sequence of training steps:

1. [`0-prerequisites`](./0-prerequisites/README.md) — module collection,
   Python environment, and Jupyter kernel setup.
2. [`1-geofabric`](./1-geofabric/README.md) — geospatial fabric
   preparation for the Karnali basin river network.
3. [`2-agnostic`](./2-agnostic/README.md) — `gistool` static layers,
   `datatool` ERA5 forcing, and `easymore` basin averaging.
4. [`3-specific`](./3-specific/README.md) — `MESHFlow` MESH model setup.
5. [`4-mesh`](./4-mesh/README.md) — compile `MESH`, run the full-year ERA5
   simulation, and extract hourly `QO` to NetCDF.

The current Nepal training focuses on the Karnali basin and uses the
geofabric under `/project/rrg-alpie/data/misc-data/Nepal_Training`, MODIS
land cover for 2015, and ERA5 forcing for all of 1980.

Last edited: December 10, 2026
