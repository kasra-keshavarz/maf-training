# Description

This directory contains the final stage of the Nepal training: compiling
[MESH](https://github.com/MESH-Model/MESH-Dev), running the full-year ERA5
simulation prepared in [`3-specific`](../3-specific/README.md), and
extracting the hourly `QO` output to NetCDF.

# Prerequisites

Complete [`3-specific`](../3-specific/README.md) first. The MESH setup is
expected at:

```console
$HOME/scratch/nepal/mesh-instance-nepal/
```

Its run options already cover 1980-01-01 00:00:00 to 1980-12-31 23:00:00
with the twelve monthly EASYMORE ERA5 forcing files. The Python environment
is not needed for this step; MESH is a Fortran executable.

# Compile MESH on the login node

Connect to a Fir login node first (`ssh login1`), then load the `scimods`
collection. It provides the `gfortran` compiler and the NetCDF Fortran
library used by MESH:

```console
module restore scimods
```

Clone and compile MESH:

```console
mkdir -p $HOME/github-repos
git clone https://github.com/MESH-Model/MESH-Dev.git $HOME/github-repos/MESH-Dev
cd $HOME/github-repos/MESH-Dev
make netcdf gfortran
```

`make netcdf gfortran` builds the serial `sa_mesh` executable with NetCDF
support. The build takes a few minutes. If
`$HOME/github-repos/MESH-Dev` already exists, update it with
`git -C $HOME/github-repos/MESH-Dev pull` instead of cloning it again.

# Copy the executable to the model setup

```console
cp $HOME/github-repos/MESH-Dev/sa_mesh $HOME/scratch/nepal/mesh-instance-nepal/
```

# Run the simulation

## Confirm hourly QO output

The `3-specific` notebook enables this automatically. If you regenerated
the setup another way, make sure `outputs_balance.txt` contains:

```text
QO      H       nc
```

instead of the commented `!QO ... csv` default.

## Run MESH

Run MESH on a compute node, for example from a JupyterLab terminal or an
interactive `salloc` session. Load the same module collection so the
executable can find its shared libraries:

```console
module restore scimods
cd $HOME/scratch/nepal/mesh-instance-nepal
./sa_mesh
```

MESH runs the full year and writes its outputs to `results/`. In addition
to `results/RFF_H_GRD.nc`, the `QO` setting writes
`results/QO_H_GRD.nc` with hourly `QO` for every subbasin. The run prints
its progress to the terminal; redirect it to a file if you want to keep the
log:

```console
./sa_mesh > mesh-1980.log 2>&1
```

# Extract hourly QO

Use `ncks` from the `scimods` collection to write a smaller NetCDF file
containing only `QO`:

```console
module restore scimods
cd $HOME/scratch/nepal/mesh-instance-nepal
ncks -O -v QO results/QO_H_GRD.nc results/QO_hourly.nc
```

`results/QO_hourly.nc` contains `QO(time, subbasin)` with 8,783 hourly
records for 1980 (MESH writes end-of-step values) and 348 subbasins.

# Troubleshooting

- If `make netcdf gfortran` reports `nf-config: command not found`, run
  `module restore scimods` first.
- If `./sa_mesh` reports missing shared libraries, load `scimods` in the
  same shell before running it.
- If `results/QO_H_GRD.nc` is missing, check that `outputs_balance.txt`
  contains `QO H nc` and rerun MESH.
- If a regenerated setup stops with `TSOLVC` or
  `BAD GROUND ITERATION TEMPERATURE`, check that
  `MESH_input_run_options.ini` contains `ITCG 1`. The notebook sets this
  for stable snow-covered ground temperatures.
- If `ncks` is not found, run `module restore scimods` first; NCO is part
  of the collection.
