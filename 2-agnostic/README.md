# Introduction

This directory automates the "model-agnostic" part of setting up
hydrological models for the Nepal training, with a focus on the Karnali
basin. It runs `gistool`, `datatool`, and `easymore` to prepare the static
geospatial layers, the meteorological forcing, and the basin-averaged
forcing, respectively. Below, each workflow is explained and the commands
that were validated for the Karnali basin geofabric are given.

The Karnali basin geofabric used throughout this material is:

```console
/project/rrg-alpie/data/misc-data/Nepal_Training/basins_aggregated.shp
```
> [!NOTE]
> This layer is produced in step #1!

It contains 348 sub-basins in `EPSG:4326`, and the polygon identifier
column is `LINKNO`. The basin polygons range from about 80.56°E to
83.68°E and 28.34°N to 30.45°N, with a total area of about 44,100 km².
This is the Karnali basin in western Nepal.

The tools used in this directory are:

1. `gistool` (version 0.3.2):
   https://www.github.com/kasra-keshavarz/gistool

   Prepares geospatial datasets such as elevation, land cover, and soil
   classes. The workflow subsets the source data to the geofabric extent
   and calculates zonal statistics for the geofabric polygons.

2. `datatool` (version 0.7.3-dev):
   https://github.com/CH-Earth/datatool

   Prepares meteorological datasets by subsetting geographical and
   temporal extents.

3. `easymore` (version 2.0.1):
   https://github.com/ShervanGharari/EASYMORE

   Calculates area-weighted averages of gridded meteorological data for
   the geofabric polygons. In this setup the targets are the sub-basins.

4. `model-agnostic.sh` (optional orchestrator):
   https://github.com/kasra-keshavarz/agnostic-orchestrator

   Runs the three workflows above in the order given by
   `model-agnostic.json`. It is optional: the individual commands below
   are the recommended starting point.

# Environment

Load the module collection and activate the Python environment before
running any of the commands:

```console
module restore scimods
source $HOME/virtual-envs/scienv/bin/activate
```

Check that the main executables are visible:

```console
which easymore
easymore --version
```

`gistool` and `datatool` load their own `StdEnv/2023` module stack inside
their worker jobs. This does not change the module stack of your current
shell when the scripts are called as commands. If you source the recipes
directly instead of executing them, run `module restore scimods` again
afterwards.

# Output layout

The commands below write to `$HOME/scratch/nepal/`:

```console
$HOME/scratch/nepal/
├── dem/
│   ├── nepal_elv.tif
│   └── nepal_stats_elv.csv
├── landcover/
│   └── MCD12Q1.061/
│       ├── nepal_2015.tif
│       └── nepal_stats_MCD12Q1.061_2015.csv
├── soil-classes/
│   ├── nepal_soil_classes.tif
│   └── nepal_stats_soil_classes.csv
├── datatool-outputs/
│   ├── nepal_ERA5_merged_198001.nc
│   ├── ...
│   └── nepal_ERA5_merged_198012.nc
└── easymore-outputs/
    ├── nepal_era5_remapped_nepal_ERA5_merged_198001.nc
    ├── ...
    └── nepal_era5_remapped_nepal_ERA5_merged_198012.nc
```

# Workflows

> [!NOTE]
> The `gistool` and `datatool` commands below include
> `--submit-job --parsable`, so they submit SLURM jobs and return
> immediately. The `easymore` command runs in the foreground; add
> `--submit-job` if you want it submitted as a SLURM job as well. To run
> everything in the foreground on a compute node, omit
> `--submit-job --parsable` from the `gistool` and `datatool` commands.

## 1. `gistool` — MERIT-Hydro mean elevation

MERIT-Hydro is available on Fir under
`/project/rrg-alpie/data/geospatial-data/MERIT-Hydro`. The `elv` variable is
the elevation layer. The command below subsets the relevant 30° × 30°
tiles (for the Karnali basin, `n00e060` and `n30e060`), builds a virtual mosaic,
subsets it to the geofabric extent, writes a GeoTIFF, and calculates the
mean elevation for every basin:

```console
$HOME/github-repos/gistool/extract-gis.sh --dataset=merit-hydro \
  --dataset-dir=/project/rrg-alpie/data/geospatial-data/MERIT-Hydro \
  --variable=elv \
  --output-dir=$HOME/scratch/nepal/dem \
  --shape-file=/project/rrg-alpie/data/misc-data/Nepal_Training/basins_aggregated.shp \
  --fid=LINKNO \
  --print-geotiff=true \
  --stat=mean,coords \
  --cache=$HOME/scratch/nepal/cache/gistool-merit \
  --prefix=nepal_ \
  --cluster=$HOME/github-repos/gistool/etc/clusters/drac.json \
  --submit-job --parsable;
```

Outputs:

- `nepal_elv.tif`: elevation mosaic for the geofabric extent.
- `nepal_stats_elv.csv`: columns `LINKNO`, `lat`, `lon`, `mean`. The
  `mean` column is the basin-averaged elevation in metres.

The MERIT-Hydro recipe does not accept `--start-date` or `--end-date`;
these arguments must be left empty. It also removes its temporary cache at
the end of the run, so use a dedicated `--cache` directory. A warning
about `$HOME/empty_dir` already existing is harmless.

## 2. `gistool` — MODIS land-cover fractions

The MODIS land-cover products are available under
`/project/rrg-alpie/data/geospatial-data/MODIS`. This training uses the
`MCD12Q1.061` collection (the most recent MODIS land-cover collection) for
2015. The command extracts the fraction of every land-cover class
inside each basin:

```console
$HOME/github-repos/gistool/extract-gis.sh --dataset=modis \
  --dataset-dir=/project/rrg-alpie/data/geospatial-data/MODIS \
  --variable=MCD12Q1.061 \
  --start-date=2015-01-01 \
  --end-date=2015-12-31 \
  --output-dir=$HOME/scratch/nepal/landcover \
  --shape-file=/project/rrg-alpie/data/misc-data/Nepal_Training/basins_aggregated.shp \
  --fid=LINKNO \
  --print-geotiff=true \
  --stat=frac,coords \
  --cache=$HOME/scratch/nepal/cache/gistool-modis \
  --prefix=nepal_ \
  --cluster=$HOME/github-repos/gistool/etc/clusters/drac.json \
  --submit-job --parsable;
```

Outputs:

- `MCD12Q1.061/nepal_2015.tif`: the land-cover raster subset to the
  geofabric extent.
- `MCD12Q1.061/nepal_stats_MCD12Q1.061_2015.csv`: columns `LINKNO`,
  `lat`, `lon`, followed by one `frac_<class>` column per land-cover class
  that occurs in the extracted raster. Each `frac_<class>` is the area
  fraction of that land-cover class in the basin, and the fractions sum to
  one (within rounding error).

The class values follow the MODIS IGBP classification; the names are
listed in
`$HOME/github-repos/gistool/var/repos/builtin/recipes/modis/modis_classes.csv`.
For the Karnali basin, classes 1, 2, 4–13, and 15–17 are present, so the CSV contains
`frac_1`, `frac_2`, `frac_4`–`frac_13`, and `frac_15`–`frac_17`. Classes 3
(Deciduous Needleleaf Forests) and 14 (Cropland/Natural Vegetation Mosaics)
do not occur in this extent. Class 255 (unclassified) does not occur in the
extracted raster.

> [!IMPORTANT]
> `--start-date` and `--end-date` must be complete dates, for example
> `2015-01-01` and `2015-12-31`. Passing only `2015` is parsed by GNU
> `date` as the current day at 20:15, which makes the recipe look for the
> wrong year directory.

The `MCD12Q1.006` collection also works by changing `--variable` to
`MCD12Q1.006`. Do not add `--include-na` for land cover unless a separate
`frac_9999` column is desired; the default excludes missing raster cells.

## 3. `gistool` — soil classes (extra practice)

MESH setups often need a dominant soil class for every basin. The USDA
soil texture map is available under
`/project/rrg-alpie/data/geospatial-data/soil_classes` as
`soil_classes.tif`. The command below subsets the raster and extracts the
majority (dominant) soil class for each basin:

```console
$HOME/github-repos/gistool/extract-gis.sh --dataset=soil_class \
  --dataset-dir=/project/rrg-alpie/data/geospatial-data/soil_classes \
  --variable=soil_classes \
  --output-dir=$HOME/scratch/nepal/soil-classes \
  --shape-file=/project/rrg-alpie/data/misc-data/Nepal_Training/basins_aggregated.shp \
  --fid=LINKNO \
  --print-geotiff=true \
  --stat=majority \
  --cache=$HOME/scratch/nepal/cache/gistool-soil \
  --prefix=nepal_ \
  --cluster=$HOME/github-repos/gistool/etc/clusters/drac.json \
  --submit-job --parsable;
```

Outputs:

- `nepal_soil_classes.tif`: soil-class raster subset to the geofabric
  extent.
- `nepal_stats_soil_classes.csv`: columns `LINKNO` and `majority`. The
  class values follow `soil_classes.csv` in the gistool recipe directory:
  `0` no data, `1` Clay, `2` Clay loam, `3` Loam, `4` Loamy sand,
  `5` Sand, `6` Sandy clay, `7` Sandy clay loam, `8` Sandy loam,
  `9` Silt, `10` Silty clay, `11` Silty clay loam, `12` Silt loam.

For the Karnali basin geofabric, the extracted majority classes are `0` (no data)
in 14 basins, `2` (Clay loam) in 113 basins, `3` (Loam) in 93 basins, and
`8` (Sandy loam) in 128 basins. The 14 basins with class `0` may need a
manual assignment or a different soil source if this layer is used for
further analysis.

> [!NOTE]
> This layer was not part of the original MERIT-Hydro/MODIS request. It is
> included as an extra practice test and to give us an idea of the soil
> texture conditions in Nepal. It is optional.

## 4. `datatool` — ERA5 forcing for MESH

The ERA5 data are available under
`/project/rrg-alpie/data/meteorological-data/era5` as monthly files named
`ERA5_merged_YYYYMM.nc`. The seven variables needed by MESH are:

| MESH variable | ERA5 name in the files | Units |
|---------------|------------------------|-------|
| surface pressure | `airpres` | Pa |
| specific humidity | `spechum` | kg kg⁻¹ |
| air temperature | `airtemp` | K |
| wind speed | `windspd` | m s⁻¹ |
| precipitation rate | `pptrate` | kg m⁻² s⁻¹ |
| downward short-wave radiation | `SWRadAtm` | W m⁻² |
| downward long-wave radiation | `LWRadAtm` | W m⁻² |

### Clone `datatool`

The command below runs `$HOME/github-repos/datatool/extract-dataset.sh`,
so clone `datatool` there once before running it:

```console
mkdir -p $HOME/github-repos
git clone https://github.com/CH-Earth/datatool.git \
  $HOME/github-repos/datatool
```

> [!TIP]
> If `$HOME/github-repos/datatool` already exists, update it with
> `git -C $HOME/github-repos/datatool pull` instead of cloning it again.
> The `main` branch is version `0.7.3-dev`, which matches the version used
> in this training.

The command below extracts all twelve monthly ERA5 files for 1980. This
is the default forcing period for the training; users run MESH for one
year.

```console
$HOME/github-repos/datatool/extract-dataset.sh --dataset=era5 \
  --dataset-dir=/project/rrg-alpie/data/meteorological-data/era5 \
  --variable=airpres,spechum,airtemp,windspd,pptrate,SWRadAtm,LWRadAtm \
  --output-dir=$HOME/scratch/nepal/datatool-outputs \
  --start-date=1980-01-01T00:00:00 \
  --end-date=1980-12-31T23:00:00 \
  --time-scale=M \
  --shape-file=/project/rrg-alpie/data/misc-data/Nepal_Training/basins_aggregated.shp \
  --prefix=nepal_ \
  --cache=$HOME/scratch/nepal/cache/datatool \
  --cluster=$HOME/github-repos/datatool/etc/clusters/drac.json \
  --submit-job --parsable;
```

Output:

- `nepal_ERA5_merged_1980MM.nc`: one file per month, from
  `nepal_ERA5_merged_198001.nc` to `nepal_ERA5_merged_198012.nc` (12
  files, 8,784 hourly time steps in total for the leap year 1980). Each
  file contains 10 latitude × 14 longitude ERA5 cells covering
  28.25°N–30.50°N and 80.50°E–83.75°E, and the seven variables listed
  above.

> [!NOTE]
> The `era5` keyword in `datatool` uses the `era5_simplified` recipe,
> which extracts the full monthly source file. The `--start-date` and
> `--end-date` arguments select which monthly files are read, but they do
> not trim the hourly records inside a month. With
> `--start-date=1980-01-01T00:00:00` and
> `--end-date=1980-12-31T23:00:00`, all twelve months of 1980 are
> extracted.

## 5. `easymore` — basin-averaged ERA5 forcing

`easymore` reads the `datatool` output, builds the area-weighted mapping
between the ERA5 grid cells and the `LINKNO` basins, and writes the
basin-averaged time series:

```console
easymore cli --case-name=nepal_era5 \
  --cache=$HOME/scratch/nepal/easymore-outputs/cache/ \
  --shapefile=/project/rrg-alpie/data/misc-data/Nepal_Training/basins_aggregated.shp \
  --shapefile-id=LINKNO \
  --source-nc="$HOME/scratch/nepal/datatool-outputs/**/*.nc*" \
  --variable-lon=longitude \
  --variable-lat=latitude \
  --variable=airpres,spechum,airtemp,windspd,pptrate,SWRadAtm,LWRadAtm \
  --remapped-var-id=LINKNO \
  --remapped-dim-id=LINKNO \
  --output-dir=$HOME/scratch/nepal/easymore-outputs/;
```

Output:

- `nepal_era5_remapped_nepal_ERA5_merged_1980MM.nc`: one file per month,
  from `..._198001.nc` to `..._198012.nc` (12 files). Each file has
  `LINKNO = 348`, a `time` dimension equal to the number of hours in that
  month, the seven basin-averaged variables, and the basin centroid
  coordinates. The files contain no missing values.

Keep the quotes around the `--source-nc` glob so that `easymore` receives
the pattern and expands it itself. The ERA5 longitude and latitude
variable names are `longitude` and `latitude`; the geofabric identifier is
`LINKNO` for both the remapped variable and dimension.

`easymore` writes one remapped output file per source NetCDF file, so the
full-year run produces 12 monthly files. Concatenate them (for example
with `ncrcat`) if a single continuous time series is needed downstream.
This behaviour was tested with the January and February 1980 ERA5 files.

The remapping weights and intermediate files are written under
`easymore-outputs/cache/`. Re-using the same `--case-name` and cache makes
subsequent runs faster. Warnings from `easymore` about NumPy 2.5
deprecations are harmless.

# Optional: running the workflows through the orchestrator

`model-agnostic.json` contains the same commands in a single
configuration file. From this directory:

```console
cd $HOME/github-repos/maf-training/2-agnostic
./model-agnostic.sh model-agnostic.json
```

The `order` section runs the three `gistool` jobs first (they are
independent), then submits the `datatool` job, and finally submits
`easymore` with a SLURM dependency on the `datatool` job. The JSON uses
`$HOME`, `$PWD`, and similar variables for paths; `model-agnostic.sh`
expands these before calling the tools. `datatool` must be run with
`--parsable` so that the job identifier can be captured for the
dependency.

The orchestrator is convenient, but it is not required. If the SLURM
queue is busy, run the five individual commands above instead. Job logs
from the orchestrator runs are written under `$HOME/.gistool/` and
`$HOME/.datatool/`.

# Results obtained for the Karnali basin geofabric

The commands above were validated with the Karnali basin geofabric on Fir:

| Output | Size/shape | Notes |
|--------|------------|-------|
| `nepal_stats_elv.csv` | 348 rows | mean basin elevation 512.2–5707.9 m, mean 3042.9 m |
| `nepal_stats_MCD12Q1.061_2015.csv` | 348 rows | fractions for the 15 MODIS classes present (3 and 14 absent) |
| `nepal_stats_soil_classes.csv` | 348 rows | dominant USDA class: 2 (113 basins), 3 (93), 8 (128), 0/no-data (14) |
| `nepal_ERA5_merged_1980MM.nc` | 12 monthly files, 8,784 × 10 × 14 in total, 7 variables | ERA5 subset for all of 1980 |
| `nepal_era5_remapped_..._1980MM.nc` | 12 monthly files, 8,784 × 348 in total, 7 variables | basin-averaged ERA5, no missing values |

# Troubleshooting notes

- Check the SLURM account and queue with
  `squeue -u $USER` and `sinfo`. The `gistool` and `datatool` cluster
  files use the `rrg-alpie_cpu` account.
- `gistool` job logs are under `$HOME/.gistool/<recipe>_<timestamp>/`;
  `datatool` job logs are under `$HOME/.datatool/<recipe>_<timestamp>/`.
- The first `gistool` run that calculates statistics restores R packages
  from `/project/rrg-alpie/local/envs/r-env`. This can take a few minutes.
  Later runs re-use the cached packages.
- The `lib-path` in the gistool cluster JSON is the shared **renv cache**
  (`exact-extract-env`) plus the `renv` source package, not a writable R
  library. Each job restores the locked package versions into a job-local
  `--cache/r-packages` directory because the shared cache is read-only.
  This is why a new `--cache` path starts with a package-restore step; the
  packages themselves are copied from the shared cache rather than
  downloaded.
- The MODIS global mosaic step can print
  `PROJ: sinu: Invalid latitude` warnings for polar tiles. The Karnali
  basin subset and statistics are unaffected.
- The MERIT-Hydro recipe uses `$HOME/empty_dir` as a cleanup helper and
  removes the `--cache` directory at the end. Use a dedicated cache path
  for every run.
- If a run is interrupted, remove its temporary cache and output files
  before re-running.
