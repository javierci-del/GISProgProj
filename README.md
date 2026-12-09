# TITLE OF PROJECT HERE

The purpose of this script is to download HAND data and process it into four categories to be imported into ArcGIS Pro

## Data source

TALK ABOUT WHERE THE HAND RASTERS COME FROM HERE

TALK ABOUT WHICH FILE IS USED FROM EACH ZIP HERE

TALK ABOUT THE STUDY AREA SHAPEFILE HERE

## Requirements

LIST THE PACKAGES NEEDED HERE

```bash
PUT THE INSTALL COMMAND HERE
```

## Configuration

TALK ABOUT THE SETTINGS SOMEONE CAN CHANGE HERE

| Variable | Default | Purpose |
|---|---|---|
| `huc8s` |  |  |
| `breaks` |  |  |
| `INVERT` |  |  |
| `STRIP` |  |  |
| `HANDFOLDER` |  |  |
| `OUT` |  |  |

## Scoring

TALK ABOUT HOW HAND VALUES ARE TURNED INTO SCORES HERE

| HAND (m) | Class | Score (`INVERT=False`) | Score (`INVERT=True`) |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

TALK ABOUT WHAT HAPPENS TO NODATA AND OUTSIDE-STUDY-AREA PIXELS HERE

## How it works

1. DESCRIBE STEP HERE
2. DESCRIBE STEP HERE
3. DESCRIBE STEP HERE
4. ADD MORE STEPS AS NEEDED

## Output

TALK ABOUT THE OUTPUT FILES AND THEIR FORMAT HERE

## Usage

TALK ABOUT HOW TO RUN THE SCRIPT HERE

```bash
PUT THE RUN COMMAND HERE
```

TALK ABOUT RERUNNING AND FAILED TILES HERE

## Script

TALK ABOUT HOW THE SCRIPT IS ORGANIZED HERE

### Imports

TALK ABOUT THE LIBRARIES AND WHAT EACH IS USED FOR HERE

```python
import re, pathlib, numpy as np, geopandas as gpd, rasterio
from pydoc import resolve
from rasterio.windows import Window
from rasterio.features import geometry_mask, geometry_window
from remotezip import RemoteZip
```

### Source URL and folders

TALK ABOUT THE URL AND THE INPUT/OUTPUT FOLDERS HERE

```python
URL = "https://web.corral.tacc.utexas.edu/nfiedata/pin2flood/texas/prod" # url for hand stuff
HANDFOLDER= pathlib.Path("hand_file") # to store og rasters and new rasters
OUT = pathlib.Path("scored")
HANDFOLDER.mkdir(exist_ok=True)
OUT.mkdir(exist_ok=True) # helps
```

### HUC8 codes

TALK ABOUT WHICH WATERSHEDS ARE INCLUDED AND WHY HERE

```python
huc8s = [ # huc8 codes to download files
    "11140206", "11140106", "11140301", "11140303", "11140305", "11140306", "11140307", "11140201",
    "11140304", "11140302", "11140101", "12010001", "12010002", "12010003", "12010004", "12010005",
    "12020001", "12020002", "12020003", "12020004", "12020005", "12020006", "12020007", "12030105",
    "12030107", "12030108", "12030201", "12030202", "12030203", "12040101", "12040102", "12040103",
    "12040104", "12040201", "12040202", "12040203", "12040204", "12040205", "12070101", "12070102",
    "12070103", "12070104", "12070205", "12090205", "12090206", "12090301", "12090302", "12090401",
    "12090402", "12100101", "12100102", "12100201", "12100202", "12100203", "12100204", "12100301",
    "12100302", "12100303", "12100304", "12100401", "12100402", "12100403", "12100404", "12100405",
    "12100406", "12100407", "12110103", "12110104", "12110105", "12110106", "12110107", "12110108",
    "12110109", "12110110", "12110111", "12110201", "12110202", "12110203", "12110204", "12110205",
    "12110206", "12110207", "12110208", "13080001", "13080002", "13080003", "13090001", "13090002",
]
print(len(huc8s), "tiles")
```

### Study area

TALK ABOUT THE STUDY AREA SHAPEFILE HERE

```python
study_area = gpd.read_file("Gulf_Coastal_Plains.shp") # this is the study area, hand pixels kept only if in here
```

### HAND cutoffs and settings

TALK ABOUT THE CUTOFFS, INVERT, AND STRIP SIZE HERE

```python
# HAND cutoffs per our research meeting
breaks = [1, 2, 4]
INVERT = False # invert, lower hand higher flooding potential
nmax = len(breaks)
STRIP = 2048 # process raster in chunks so pc doesn't implode
```

### Skip tiles already processed

TALK ABOUT HOW FINISHED TILES ARE SKIPPED AND THE PARTIAL FILE HERE

```python
def process(h8):   # if already processed a hud don't have to rerun
    dest = OUT / (h8 + "_score.tif")
    if dest.exists():
        print("did it already, skipping" + str(h8))
        return
    temp = OUT / (h8 + "_score.partial.tif") # raster here while it's being processed
    hand_file = None
```

### Download HAND raster

TALK ABOUT HOW THE HAND FILE IS PULLED FROM THE ZIP HERE

```python
    try: # download hands
        with RemoteZip(URL + "/" + h8 + ".zip") as z:
            for f in z.infolist():
                if f.filename.endswith("rem_zeroed_masked_healed.tif"):
                    hand_file = HANDFOLDER / f.filename
                    z.extract(f, HANDFOLDER)
                    break #leave loop after file found
```

### Window around study area

TALK ABOUT READING ONLY THE PART OF THE RASTER INSIDE THE STUDY AREA HERE

```python
        with rasterio.open(hand_file) as sourceraster:
            shapes = study_area.to_crs(sourceraster.crs).geometry
            geowindow = geometry_window(sourceraster, shapes) # box around study area read only that part of raster

            row = int(np.floor(geowindow.row_off)) # round floor to keep edge pixels
            col = int(np.floor(geowindow.col_off))
            row = max(row, 0) # NO negatives
            col = max(col, 0)

            height = int(np.ceil(geowindow.height)) # round ceil
            width = int(np.ceil(geowindow.width))
            height = min(height, sourceraster.height - row) # stay within bounds
            width = min(width, sourceraster.width - col)
```

### New raster settings

TALK ABOUT THE OUTPUT RASTER PROFILE HERE

```python
            prof = sourceraster.profile.copy()# new raster
            prof.update(width=width,
                        height=height,
                        transform=sourceraster.window_transform(Window(col, row, width, height)),
                        dtype="float32",
                        nodata=-9999,
                        count=1,
                        compress="lzw",
                        tiled=True,
                        blockxsize=512,
                        blockysize=512)
```

### Process in strips and mask to study area

TALK ABOUT READING IN CHUNKS AND MASKING PIXELS OUTSIDE THE STUDY AREA HERE

```python
            with rasterio.open(temp, "w", **prof) as end:
                for r in range(0, height, STRIP):
                    rows = min(STRIP, height - r)
                    win = Window(col, row + r, width, rows)
                    rasarray = sourceraster.read(1, window=win).astype("float32")

                    # only count pixel if within study area
                    inside = ~geometry_mask(shapes, out_shape=rasarray.shape, transform=sourceraster.window_transform(win))
```

### Remove bad pixels

TALK ABOUT WHICH PIXELS ARE THROWN OUT HERE

```python
                    # remove pixels with hand value that doesn't work
                    bad = np.isnan(rasarray)
                    if sourceraster.nodata is not None:
                        bad[rasarray == sourceraster.nodata] = True
                    bad[~inside] = True
```

### Score HAND values

TALK ABOUT HOW THE SCORES ARE CALCULATED AND WRITTEN HERE

```python
                    #score hand values per meeting cutoffs
                    score = np.digitize(rasarray, breaks) / nmax # score
                    if INVERT == True:
                        score = 1 - score
                    score[bad] = -9999
                    end.write(score.astype("float32"), 1, window=Window(0, r, width, rows))
```

### Finalize output

TALK ABOUT WHY THE PARTIAL FILE IS RENAMED AT THE END HERE

```python
        temp.replace(dest) # don't leave out incomplete files it'll screw you over
        print("finished " + h8)
```

### Delete original download

TALK ABOUT CLEANING UP THE DOWNLOADED RASTER HERE

```python
    # delete original downloaded
    finally:
        if hand_file is not None and hand_file.exists():
            hand_file.unlink()
```

### Run all tiles

TALK ABOUT THE MAIN LOOP AND ERROR HANDLING HERE

```python
failed = []
n = 1

for h8 in huc8s:
    print("Processing " + str(n) + " out of " + str(len(huc8s)) + " code: " + str(h8))
    try:
        process(h8)
    except:
        print(h8 + " error")
        failed.append(h8)
    n += 1
```

### Report failed tiles

TALK ABOUT THE FINAL SUMMARY HERE

```python
endresult = 0
print("Script finished")
if len(failed) > 0:
    endresult = failed
    print("Failed tiles: ")
    for tile in failed:
        print(tile +"\n")
```
