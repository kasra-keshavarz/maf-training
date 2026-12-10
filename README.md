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
The [requirements_fir.txt](./0-prerequisites/requirements_fir.txt) file is
an exact lock of the packages installed inside the virtual environment. The
binary packages from the `scimods` collection (NumPy, SciPy, GDAL, netCDF4,
MPI, etc.) are provided by the modules and are not duplicated in the lock.

> [!NOTE]
> The `scienv` environment must be created with `--system-site-packages`
> after loading the `scimods` collection. The lock file is installed with
> `--no-deps`; this is intentional and reproduces the exact venv layer.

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
> and would like a fresh start, move or delete the previous one. For
> example, run `mv $HOME/virtual-envs/scienv $HOME/virtual-envs/scienv.backup`.
> You may also remove the associated Jupyter kernel with
> `jupyter kernelspec remove scienv` command.

After switching to a login node, load the module collection and create the
virtual environment. The `--system-site-packages` flag is required so the
binary packages provided by the modules are visible inside the environment:
```console
module restore scimods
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
packages for the venv layer:
```console
pip install --no-deps -r $HOME/github-repos/maf/0-prerequisites/requirements_fir.txt
```
The `--no-deps` flag is intentional: the lock file is complete, and the
module collection provides the remaining binary dependencies.

EASYMORE, Hydrant, and MeshFlow are installed from their Git remotes.
EASYMORE contains a large `examples/data` directory, so use a sparse
checkout to download only the package files:
```console
easymore_src="$(mktemp -d)"
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/ShervanGharari/EASYMORE.git "$easymore_src"
git -C "$easymore_src" sparse-checkout set --skip-checks \
  src setup.py README.md LICENSE
pip install --no-deps "$easymore_src"
rm -rf "$easymore_src"
```

Install Hydrant and MeshFlow directly from their Git remotes:
```console
pip install --no-deps \
  "hydrant @ git+https://github.com/kasra-keshavarz/hydrant.git@1b320aa0707764f951c44b6ed05498f7f10f54c4" \
  "meshflow @ git+https://github.com/CH-Earth/meshflow.git@5d2a57e8486556be4212d5a6c59186b9f668333e"
```

> [!NOTE]
> `pip check` may report that `easymore` requires `datetime`. This is a
> metadata error in EASYMORE: the code uses Python's standard-library
> `datetime` module, so the warning is safe to ignore.

Once `scienv` is ready, create a small kernel launcher. The launcher loads
`scimods` before starting Python, so the kernel uses the 2026 module stack
even if JupyterLab itself started with the default collection:
```console
cat > $HOME/virtual-envs/scienv/bin/start-kernel.sh <<'EOF'
#!/bin/bash
source /cvmfs/soft.computecanada.ca/gentoo/2026/x86-64-v3/usr/share/Lmod/init/bash
module restore scimods >/dev/null 2>&1 || {
  echo "ERROR: could not restore the scimods module collection" >&2
  exit 1
}
exec "$HOME/virtual-envs/scienv/bin/python" -m ipykernel_launcher "$@"
EOF
chmod +x $HOME/virtual-envs/scienv/bin/start-kernel.sh
```

Register the launcher as a Jupyter kernel:
```console
kernel_dir="$HOME/.local/share/jupyter/kernels/scienv"
mkdir -p "$kernel_dir"
cat > "$kernel_dir/kernel.json" <<EOF
{
  "argv": [
    "$HOME/virtual-envs/scienv/bin/start-kernel.sh",
    "-f",
    "{connection_file}"
  ],
  "display_name": "Python (scienv)",
  "language": "python",
  "metadata": {
    "debugger": true
  }
}
EOF
```

Once added as a kernel, you can select your virtual environment within your
Jupyter sessions.
![Virtual environment within a Jupyter Session](./0-prerequisites/img/jupyter-venv.png)

Last edited: December 9, 2026
