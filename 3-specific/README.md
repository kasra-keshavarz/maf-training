# Description

This directory contains the model-specific stage of the Nepal training,
focused on the Karnali basin. It uses the `MESHFlow` Python package to
build a complete `MESH` model setup from the model-agnostic products
prepared in [`2-agnostic`](../2-agnostic/README.md).

The current workflow is in:

```console
meshflow_nepal.ipynb
```

# Prerequisites

Complete the model-agnostic stage first. The MESH setup expects these
products under `$HOME/scratch/nepal/`:

```console
$HOME/scratch/nepal/
├── landcover/MCD12Q1.061/nepal_stats_MCD12Q1.061_2015.csv
└── easymore-outputs/nepal_era5_remapped_nepal_ERA5_merged_1980MM.nc
```

The geofabric is read directly from:

```console
/project/rrg-alpie/data/misc-data/Nepal_Training/
├── basins_aggregated.shp
└── streams_aggregated.shp
```

This is the Karnali basin in western Nepal. Both shapefiles use `LINKNO`
as the unique basin/river identifier and `DSLINKNO` as the downstream
identifier (`-9999` for the outlet). The streams layer provides `Length`
(m), `Slope`, and `strmOrder` for the MESH drainage database.

Load the environment before starting Jupyter or running the notebook:

```console
module restore scimods
source $HOME/virtual-envs/scienv/bin/activate
```

Select the **Python (scienv)** kernel in JupyterLab. The registered `scienv`
kernel points to `$HOME/virtual-envs/scienv/bin/python`.

# Running the notebook

Open `meshflow_nepal.ipynb` and run the cells from top to bottom. The
notebook:

1. Reads the geofabric, MODIS land-cover fractions, and EASYMORE ERA5
   forcing.
2. Builds the MESH drainage database and forcing files with MESHFlow.
3. Validates the generated drainage database and forcing files.
4. Optionally runs a five-day MESH smoke test.

The default configuration is:

| Setting | Value |
|---------|-------|
| Main basin/river ID | `LINKNO` |
| Downstream ID | `DSLINKNO` |
| Outlet sentinel | `-9999` |
| Land-cover mode | `fractional` |
| MODIS land-cover classes | 15 classes present in the Karnali basin |
| Number of GRUs | 15 land-cover GRUs + 1 dummy (`NGRU = 16`) |
| Forcing files | 12 monthly EASYMORE files |
| Forcing variables | `airpres`, `spechum`, `airtemp`, `windspd`, `pptrate`, `SWRadAtm`, `LWRadAtm` |
| Simulation period | 1980-01-01 00:00:00 to 1980-12-31 23:00:00 |
| Forcing/model time zone | `UTC` |
| MESH dimension names | `NGRU` for GRUs, `subbasin` for HRUs |

`forcing_time_zone` and `model_time_zone` are both set to `UTC`. This avoids
a fractional-hour time shift for Nepal Standard Time (UTC+05:45) and keeps
the forcing dates aligned with the simulation dates.

# Outputs

The notebook writes the complete setup to:

```console
$HOME/scratch/nepal/mesh-instance-nepal/
├── MESH_drainage_database.nc
├── MESH_parameters_CLASS.ini
├── MESH_parameters_hydrology.ini
├── MESH_parameters.txt
├── MESH_input_run_options.ini
├── MESH_input_soil_levels.txt
├── MESH_input_streamflow.txt
├── MESH_input_reservoir.txt
├── forcing_files_list.txt
├── forcings/
│   └── nepal_era5_remapped_..._1980MM.nc   (12 files)
└── results/
```

To run the full year with a MESH executable:

```console
cd $HOME/scratch/nepal/mesh-instance-nepal
/path/to/sa_mesh
```

The generated run options already cover the full 1980 simulation. Use the
five-day smoke test in the notebook first if you are validating a new
environment.

# Validation results

The Karnali basin setup was validated with MESHFlow `0.2.0-dev` and the
MESH `sa_mesh` executable:

- Drainage database: **348 subbasins**, **15 land-cover GRUs + 1 dummy**,
  5 river classes, 1 outlet (`Next = 0` at the outlet), and
  **44,257 km²** total area in the equal-area projection.
- GRU fractions match the MODIS land-cover CSV exactly, and each subbasin's
  fractions sum to 1.0.
- Channel length and slope match `Length` and `Slope` from
  `streams_aggregated.shp`.
- Forcing: 12 monthly files, 348 subbasins, 8,784 hourly time steps, seven
  variables, and the forcing basin order matches the drainage database.
- Five-day MESH smoke test (1–5 January 1980): the model terminated
  normally with return code 0 and produced `results/RFF_H_GRD.nc`.
  Basin water-balance totals were approximately 18.91 mm precipitation,
  2.52 mm evapotranspiration, 0.041 mm total runoff, and 14.77 mm change in
  storage.

The outlet `Next` warning is expected for the terminal outlet.

# MESHFlow version note

The setup is built with MESHFlow commit `ec5b98e`, which is pinned in
[`0-prerequisites/requirements_fir.txt`](../0-prerequisites/requirements_fir.txt).
This commit includes the hydrology comment-spacing fix.

Older MESHFlow commits can write a comment directly after the last routing
value when five river classes are present, for example
`1.000E-05# comment for line`. MESH reads `1.000E-05#` as the last value
and stops with `Error converting channel routing parameter FLZ`. Install the
pinned commit from `requirements_fir.txt` to avoid this.

# Soil classes

The optional soil-class layer produced in `2-agnostic` is **not** consumed
automatically by `MESHFlow 0.2.0-dev`. The current CLASS configuration uses
the GWF default soil texture values per land-cover GRU. The soil-class
raster and majority-class CSV are still useful for a later customized
CLASS setup, but they require manual work to map to MESH soil parameters.

# Troubleshooting

- Run `module restore scimods` and activate the Python environment before
  launching the notebook. The MESH binary itself is linked against the
  `StdEnv/2023` libraries; the notebook calls a prebuilt `sa_mesh` if it is
  available at `$HOME/github-repos/MESH-Dev/sa_mesh`.
- If `MESHFlow` warns that a forcing directory already exists, it is
  overwriting the previous forcing files. This is expected when re-running
  the notebook.
- If MESH stops with `Error converting channel routing parameter FLZ`, the
  installed MESHFlow is older than commit `ec5b98e`. Reinstall the pinned
  version from `0-prerequisites/requirements_fir.txt`.
- The notebook's five-day validation writes to
  `$HOME/scratch/nepal/mesh-validation-5day/` so the full-year setup in
  `mesh-instance-nepal/` is not modified.

Last edited: December 10, 2026
