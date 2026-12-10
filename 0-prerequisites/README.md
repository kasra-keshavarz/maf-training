# Description

This directory contains the prerequisite material for the Nepal training:

- [`requirements_fir.txt`](./requirements_fir.txt): exact lock of the Python
  packages installed in the `scienv` virtual environment on Fir, including
  EASYMORE, Hydrant, and MeshFlow from pinned Git commits. The steps to
  create the `scimods` Lmod collection and the virtual environment are in the
  [repository README](../README.md).
- [`img/nepal-hydrology.jpg`](./img/nepal-hydrology.jpg): banner image used
  at the top of the repository README. It shows Nepal's national border and
  major rivers.

# Extracting the Copernicus DEM with GISTool

The geospatial fabric and model setup steps (directories `1-geofabric`,
`2-agnostic`, and `3-specific`) need a digital elevation model (DEM) for
Nepal. The Copernicus GLO-30 DEM is available on Fir under
`/project/rrg-alpie/data/geospatial-data/copernicus/glo-30`. GISTool selects
all Copernicus tiles that overlap Nepal and merges them into a single
GeoTIFF in one command.

## Clone GISTool

Connect to a Fir login node again:

```console
ssh login1
```

Then clone the GISTool repository in your home folder:

```console
mkdir -p $HOME/github-repos
git clone https://github.com/CH-Earth/gistool.git $HOME/github-repos/gistool
```

> [!TIP]
> If `$HOME/github-repos/gistool` already exists, update it with
> `git -C $HOME/github-repos/gistool pull` instead of cloning it again.

## Extract the DEM for Nepal

Nepal is approximately bounded by 26.35°N–30.45°N and 80.05°E–88.20°E.
From the login node, run:

```console
$HOME/github-repos/gistool/extract-gis.sh --dataset=copernicus-glo30 \
  --dataset-dir=/project/rrg-alpie/data/geospatial-data/copernicus/glo-30 \
  --variable=dem \
  --print-geotiff=true \
  --lat-lims=26.35,30.45 \
  --lon-lims=80.05,88.20 \
  --output-dir=$HOME/scratch/nepal/dem \
  --prefix=nepal_ \
  --cache=$HOME/scratch/nepal/cache \
  --cluster=$HOME/github-repos/gistool/etc/clusters/drac.json
  -j;
```

GISTool selects the 45 Copernicus tiles that overlap the bounding box,
builds a virtual mosaic, and subsets it to the requested extent. The command
takes about a minute and writes a single file:

```console
$HOME/scratch/nepal/dem/nepal_dem.tif
```

The file is about 1.4 GB. Keep it in that location; steps 1, 2, and 3 use
this DEM later in the training.

> [!NOTE]
> GISTool loads its own module stack for the extraction. If you use
> `scimods` in the same shell, run `module restore scimods` afterwards
> before returning to the Python environment.

Last edited: December 10, 2026
