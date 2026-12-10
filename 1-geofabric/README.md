# Lake Delineation Tool

**Setup and a first run**

Reservoir-aware watershed delineation for large domains on HPC (Alliance FIR).

**Author:** Tyler Thompson  
**Repository:** [github.com/T-Thomp/LakeDelineationTool](https://github.com/T-Thomp/LakeDelineationTool)  
**TauDEM:** [github.com/dtarb/TauDEM](https://github.com/dtarb/TauDEM)

---

## Background

Standard delineation methods do not explicitly include reservoirs. DEMs are updated often, so reproducible and automated workflows are needed to keep up.

## How the workflow works

### Pipeline sketch

1. **DEM** → TauDEM → original delineated watershed  
2. **Lake shapefile** + lake raster edit → corrected flow direction raster  
3. TauDEM again → intermediate delineated watersheds  
4. Lake / river intersections, WSC gauges, and optional **outlet override** → pour points  
5. TauDEM again → final delineated watersheds  
6. Merge basins → optional basin aggregation → clean geofabric  

### Three TauDEM passes

| Pass | What it does |
|------|----------------|
| **1** | Builds an initial delineation so lakes can be written into the flow-direction raster. Every lake cell is routed toward a single outlet. |
| **2** | Rebuilds the network on the corrected flow grid and finds inflow and outflow pour points for every lake. |
| **3** | Snaps pour points and delineates those watersheds. Lake basins are merged into one unit; basins with no streams and streams with no basins are fixed. Smaller headwater basins can be aggregated into larger basins. |

Scripts live in `code/`. **Do not edit them for a new watershed.** A new study is a settings file plus the DEM, lakes, and gauges.

---

## Setup

### 1. Clone and compile TauDEM

Once per user on FIR. **Clone on a login node.** Compile on a **compute node**. If you update TauDEM, recompile.

On a login node:

```bash
git clone https://github.com/dtarb/TauDEM.git $HOME/github-repos/TauDEM
```

On a compute node:

```bash
module restore scimods
cd $HOME/github-repos/TauDEM
mv config.cmake config.cmake.arm
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX="$HOME/.local/bin/taudem"
cmake --build . -j 4
cmake --install .
ls ~/.local/bin/taudem
```

---

### 2. Add the build to `~/.bashrc`

```bash
nano ~/.bashrc
```

Arrow to the bottom of the file and add:

```bash
export PATH="$HOME/.local/bin/taudem:$PATH"
```

Save and exit (`Ctrl+O`, Enter, `Ctrl+X`), then:

```bash
source ~/.bashrc
which pitremove
```

`which pitremove` should print something like `~/.local/bin/taudem/pitremove`.

---

### 3. Clone the Lake Delineation Tool

On a **login node**:

```bash
cd ~/github-repos
git clone https://github.com/T-Thomp/LakeDelineationTool.git
cd LakeDelineationTool
```

- Job script: `Delineation-Workflow.slurm`
- Pipeline code: `code/` (leave alone for a new study)
- A new study = settings file + DEM + lakes + gauges

---

### 4. Write `study_settings.py`

```bash
cp study_settings.example.py study_settings.py
```

If you want a project folder, create one and move `study_settings.py` into it.

Set at least:

| Setting | Notes |
|---------|--------|
| `INPUT_DEM` | Elevation GeoTIFF |
| `INPUT_LAKES` | Lake polygons (HydroLAKES by default) |
| `INPUT_GAUGES` | One or more HYDAT SQLite / CSV / point files |
| `STREAM_THRESHOLD` | Stream-source area in cells. `5555` cells is about 5 km² on a 30×30 m raster |
| Lake size / type | HydroLAKES types **2** and **3** are human-made / regulated reservoirs |
| `LAKE_DELINEATION_ROOT` | `None` writes outputs beside the settings file. Prefer pointing this at your study folder |

Keep large rasters on **project storage** or **scratch**, not a small home quota.

#### Example (Bow River around Calgary)

Recommended: set `LAKE_DELINEATION_ROOT` to the study folder.

```python
from pathlib import Path

LAKE_DELINEATION_ROOT = Path.home() / "scratch" / "OSM" / "southSaskDelineation" / "bow-calgary"

INPUT_DEM = Path.home() / "scratch" / "OSM" / "burned" / "bow-bassano-elv_burned.tif"
STREAM_THRESHOLD = 5555
MIN_SUB_AREA = 100.0

INPUT_LAKES = Path.home() / "projects" / "def-alpie_cpu" / "shared_data" / "hydrolake" / "HydroLAKES_polys_v10.shp"
LAKE_COLUMNS = {
    "id": "Hylak_id",
    "area": "Lake_area",
    "type": "Lake_type",
}
LAKE_MIN_AREA_SQKM = 50.0
LAKE_KEEP_TYPES = (2, 3)
LAKE_TYPES_MUST_MATCH = False

INPUT_GAUGES = [
    {
        "name": "HYDAT",
        "path": Path.home() / "projects" / "def-alpie_cpu" / "shared_data" / "Hydat.sqlite3",
    },
    # {"name": "provincial", "path": Path("provincial_gauges.shp"),
    #  "columns": {"id": "STN_ID", "name": "STN_NAME"}},
    # {"name": "extra", "path": Path("extra_gauges.csv"),
    #  "columns": {"id": "id", "name": "station", "latitude": "lat", "longitude": "lon"}},
]
```

#### Disclaimers

- `outlet_override.csv` must be in the **study root** to be used.
- Same for `stream_conditioning.csv`.

---

### 5. Validate before you submit

```bash
python3 code/validate_study.py --settings /path/to/study_settings.py
```

It must print the DEM, the lakes, and every gauge file. Stop and fix paths if anything is missing.

---

### 6. Adjust the Slurm script

Confirm modules, `VENV`, and `#SBATCH --account` in `Delineation-Workflow.slurm`.

| Item | Default / tip |
|------|----------------|
| Account | Checked-in account is `rrg-alpie` — change it if you cannot use that allocation |
| Scale | Original ask: 250 tasks, 5 GB each, 5 hours |
| Small DEM test | Start with `--ntasks=8` and `--time=01:00:00` |
| `FLOWPATH_NCORES` | Set to `4` |
| `VENV` | Should be `~/virtual-envs/scienv/bin/activate` |

---

### 7. Submit the test run (login node)

```bash
module restore scimods
source ~/virtual-envs/scienv/bin/activate
sbatch /path/to/Delineation-Workflow.slurm
squeue -u $USER
```

From a login node, `sbatch` defaults to the `study_settings.py` in your **current working directory**. If it cannot find that file, it tries `study_settings.py` next to the Slurm script.

---

### 8. Verify the results

1. Check outputs in GIS and confirm they look correct.  
2. Resubmit with adjusted lake outflow locations using `outlet_override.csv` if needed.  
3. You can comment out scripts and TauDEM steps you do not need in the Slurm file. The flow-direction raster step is the longest; on later runs when only adjusting outlets, commenting those lines out saves time.

---

## Questions

- Tool: [github.com/T-Thomp/LakeDelineationTool](https://github.com/T-Thomp/LakeDelineationTool)  
- TauDEM: [github.com/dtarb/TauDEM](https://github.com/dtarb/TauDEM)  
- Contact: Tyler Thompson
