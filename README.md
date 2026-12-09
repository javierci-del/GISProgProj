# HAND Scoring – Texas Gulf Coastal Plains

Downloads HAND (Height Above Nearest Drainage) rasters from the NFIE Pin2Flood archive for a list of HUC8 watersheds, clips them to the Gulf Coastal Plains study area, and reclassifies HAND values into normalized 0–1 scores.

## Data source

- HAND rasters: `https://web.corral.tacc.utexas.edu/nfiedata/pin2flood/texas/prod/<HUC8>.zip`
- File used from each zip: `*rem_zeroed_masked_healed.tif`
- Study area: `Gulf_Coastal_Plains.shp` (must be in the working directory)

## Requirements

```bash
pip install numpy geopandas rasterio remotezip
```

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `huc8s` | 88 codes | HUC8 watersheds to process |
| `breaks` | `[1, 2, 4]` | HAND cutoffs (m), set at research meeting |
| `INVERT` | `False` | If `True`, scores are flipped (`1 - score`) |
| `STRIP` | `2048` | Rows read per chunk to limit memory use |
| `HANDFOLDER` | `hand_file/` | Temporary storage for downloaded rasters |
| `OUT` | `scored/` | Output folder for scored rasters |

## Scoring

`np.digitize(HAND, breaks) / len(breaks)`:

| HAND (m) | Class | Score (`INVERT=False`) | Score (`INVERT=True`) |
|---|---|---|---|
| < 1 | 0 | 0.00 | 1.00 |
| 1 – < 2 | 1 | 0.33 | 0.67 |
| 2 – < 4 | 2 | 0.67 | 0.33 |
| ≥ 4 | 3 | 1.00 | 0.00 |

Pixels that are NaN, source nodata, or outside the study area are set to `-9999`.

## How it works

1. For each HUC8, skip it if `scored/<HUC8>_score.tif` already exists.
2. Pull only the HAND `.tif` out of the remote zip (`RemoteZip`, no full download).
3. Compute the raster window covering the study area and read only that part.
4. Process in strips of `STRIP` rows: mask to study area, score, write.
5. Write to `<HUC8>_score.partial.tif`, rename to `<HUC8>_score.tif` only on success.
6. Delete the downloaded HAND raster.
7. Failed HUC8s are collected and printed at the end.

## Output

- `scored/<HUC8>_score.tif` – float32, LZW-compressed, tiled (512×512), nodata `-9999`, same CRS as source HAND raster.

## Usage

```bash
python hand_score.py
```

Rerunning resumes where it left off; only missing or failed tiles are processed.

## Script

```python
import re, pathlib, numpy as np, geopandas as gpd, rasterio
from pydoc import resolve
from rasterio.windows import Window
from rasterio.features import geometry_mask, geometry_window
from remotezip import RemoteZip

URL = "https://web.corral.tacc.utexas.edu/nfiedata/pin2flood/texas/prod" # url for hand stuff
HANDFOLDER= pathlib.Path("hand_file") # to store og rasters and new rasters
OUT = pathlib.Path("scored")
HANDFOLDER.mkdir(exist_ok=True)
OUT.mkdir(exist_ok=True) # helps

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
study_area = gpd.read_file("Gulf_Coastal_Plains.shp") # this is the study area, hand pixels kept only if in here

# HAND cutoffs per our research meeting
breaks = [1, 2, 4]
INVERT = False # invert, lower hand higher flooding potential
nmax = len(breaks)
STRIP = 2048 # process raster in chunks so pc doesn't implode

def process(h8):   # if already processed a hud don't have to rerun
    dest = OUT / (h8 + "_score.tif")
    if dest.exists():
        print("did it already, skipping" + str(h8))
        return
    temp = OUT / (h8 + "_score.partial.tif") # raster here while it's being processed
    hand_file = None


    try: # download hands
        with RemoteZip(URL + "/" + h8 + ".zip") as z:
            for f in z.infolist():
                if f.filename.endswith("rem_zeroed_masked_healed.tif"):
                    hand_file = HANDFOLDER / f.filename
                    z.extract(f, HANDFOLDER)
                    break #leave loop after file found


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

            with rasterio.open(temp, "w", **prof) as end:
                for r in range(0, height, STRIP):
                    rows = min(STRIP, height - r)
                    win = Window(col, row + r, width, rows)
                    rasarray = sourceraster.read(1, window=win).astype("float32")

                    # only count pixel if within study area
                    inside = ~geometry_mask(shapes, out_shape=rasarray.shape, transform=sourceraster.window_transform(win))
                    # remove pixels with hand value that doesn't work
                    bad = np.isnan(rasarray)
                    if sourceraster.nodata is not None:
                        bad[rasarray == sourceraster.nodata] = True
                    bad[~inside] = True


                    #score hand values per meeting cutoffs
                    score = np.digitize(rasarray, breaks) / nmax # score
                    if INVERT == True:
                        score = 1 - score
                    score[bad] = -9999
                    end.write(score.astype("float32"), 1, window=Window(0, r, width, rows))

        temp.replace(dest) # don't leave out incomplete files it'll screw you over
        print("finished " + h8)


    # delete original downloaded
    finally:
        if hand_file is not None and hand_file.exists():
            hand_file.unlink()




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


endresult = 0
print("Script finished")
if len(failed) > 0:
    endresult = failed
    print("Failed tiles: ")
    for tile in failed:
        print(tile +"\n")
```
