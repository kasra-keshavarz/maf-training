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
3. Enables hourly `QO` output in `outputs_balance.txt`.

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
| Forcing/model time zone | `UTC` (simplifying assumption; see below) |
| MESH dimension names | `NGRU` for GRUs, `subbasin` for HRUs |
| Measurement heights | 10 m wind, 10 m temperature/humidity, 50 m CLASS blending height (`ZBLD`) |
| GRU parameters | FIAT publication defaults: broadleaf `sdep = 4.1`, split mixed forest, shrubland/wetland classes, urban/water overrides |
| Temperature iteration | `ITCG = 1` (bisection) for stable snow-covered ground temperatures |

> [!CAUTION]
> `forcing_time_zone` and `model_time_zone` are both set to `UTC`. This is a
> simplifying assumption: it avoids a fractional-hour time shift for Nepal
> Standard Time (UTC+05:45) and keeps the forcing dates aligned with the
> simulation dates. On a real run for Nepal you would need to adjust the time
> zone to Nepal Standard Time. MESH does not currently support the 45-minute
> offset, but fractional-hour time shifts are expected to be supported in the
> near future.

ERA5 `pptrate` is stored in kg m⁻² s⁻¹, which is numerically identical to
mm s⁻¹ for water. MESHFlow therefore uses `millimeter / second` for both the
input and output precipitation units.

The GRU parameter choices follow the FIAT publication test cases
(`camels-spat-headwaters/single-basin-fractional-gru`): broadleaf
`sdep = 4.1`, a split mixed-forest GRU, shrubland/wetland classes, and the
published urban and water overrides. Crop `LAMN` is explicitly set to 0,
and the urban GRU uses `zsnl = 0.5`. The run options also use `ITCG = 1`;
the default Newton-Raphson scheme (`ITCG = 2`) can diverge in snow-covered
high-elevation tiles.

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
├── outputs_balance.txt
├── forcing_files_list.txt
├── forcings/
│   └── nepal_era5_remapped_..._1980MM.nc   (12 files)
└── results/
```

To compile the MESH executable and run the full year, follow
[`4-mesh`](../4-mesh/README.md). The generated run options already cover the
full 1980 simulation.

# Full-year validation

The full-year 1980 run completes normally with `ITCG = 1` and writes
`results/RFF_H_GRD.nc` and `results/QO_H_GRD.nc`. The basin water balance is
1,515.99 mm precipitation, 544.42 mm evapotranspiration, 752.68 mm runoff,
and +225.32 mm storage change. `QO_H_GRD.nc` contains 8,783 hourly records
(end-of-step output) for 348 subbasins. The QO-only extraction command is in
[`4-mesh`](../4-mesh/README.md).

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
  launching the notebook. The MESH executable is not part of MESHFlow;
  compile it with [`4-mesh`](../4-mesh/README.md).
- If `MESHFlow` warns that a forcing directory already exists, it is
  overwriting the previous forcing files. This is expected when re-running
  the notebook.
- If MESH stops with `Error converting channel routing parameter FLZ`, the
  installed MESHFlow is older than commit `ec5b98e`. Reinstall the pinned
  version from `0-prerequisites/requirements_fir.txt`.

Last edited: December 10, 2026
