# Pleiades Neo Processing Pipeline

End-to-end Python pipeline for processing **Pleiades Neo PMS-FS** multispectral imagery (RGB + NED) into **analysis-ready surface reflectance and vegetation indices**.

The pipeline is implemented in:

> `neo_raw_proc_pipeline_v12.py`

and is designed for **DEM-based RPC orthorectification**, robust **co-registration**, and **Py6S-based atmospheric correction**, producing aligned, radiometrically consistent data ready for downstream ecological / remote sensing analysis.

---

## Key Features

- **Multi-tile handling (R1C1 / R2C1, etc.)**
  - Automatically discovers Pleiades Neo tiles:
    - `..._RGB_R1C1.TIF`, `..._RGB_R2C1.TIF`, …
    - `..._NED_R1C1.TIF`, `..._NED_R2C1.TIF`, …
  - Builds **VRT mosaics** (RGB + NED) with **RPC metadata injected** so `gdalwarp -rpc` works on the full swath.

- **RPC DEM orthorectification**
  - Uses `gdalwarp -rpc -to RPC_DEM=DEM.tif` to orthorectify RGB and NED mosaics to **EPSG:7853** (GDA2020 / MGA Zone, configurable).
  - Handles both **DIMAP XML** and **IMG_*.TIF/VRT** inputs, automatically switching to the correct DIMAP if RPCs are not visible in the TIFF.

- **RGB + NED band stacking**
  - Combines orthorectified RGB and NED products into a single multiband GeoTIFF:
    - (R, G, B, NIR, RedEdge, “Other/DeepBlue”)

- **Standardised 30 cm pixel size**
  - Resamples the stacked mosaic to **0.3 m** spatial resolution via `gdalwarp`.

- **Spatial clipping to a reference base**
  - Clips and aligns the product to a **reference orthorectified mosaic** (e.g. an Oct-2024 base).
  - Ensures consistent **extent**, **pixel size**, and **grid alignment** across acquisitions.

- **Sub-pixel co-registration (AROSICS)**
  - Uses `AROSICS.CO

REG` with multiple strategies:
    - Different window sizes, max shifts, and optional Gaussian blur.
  - Reprojects the moving image onto the reference grid before AROSICS.
  - Produces a sub-pixel aligned product suitable for time-series analysis.

- **Solar geometry extraction from DIMAP**
  - Parses DIMAP XML to derive:
    - Acquisition date/time
    - Approximate scene centre latitude/longitude
    - **Solar zenith and azimuth** (via PySolar)

- **Radiometric metadata inspection**
  - `check_pleiades_dimap(...)` summarises:
    - `RADIOMETRIC_PROCESSING` (e.g. `REFLECTANCE`)
    - `ATMOSPHERIC_RADIOMETRIC_SETTING` (e.g. `RAYLEIGH`)
    - Quantification value (e.g. 10000)
    - Whether the product is **ready for Py6S** (TOA reflectance with known scale).

- **Py6S-based atmospheric correction**
  - Assumes **PNEO REFLECTANCE** products (Rayleigh corrected, scaled by 10000).
  - Uses Py6S (SixS model) per band:
    - Tropical atmosphere + Continental aerosol (configurable)
    - Site altitude (~77 m, configurable)
    - AOT550 (default 0.1, configurable)
  - Performs a **full 6S-style inversion**:
    - Converts TOA reflectance → **surface reflectance (0–1)**.
  - Writes a per-band **QA CSV**:
    - TOA min/mean/max and SR min/mean/max per band.

- **Band re-ordering by wavelength**
  - Uses LUT constants via `confirm_neo_band_order` to obtain per-band wavelengths.
  - Reorders bands ascending by wavelength and sets informative band descriptions:
    - e.g. `R (0.6540 µm)`, `NIR (0.8280 µm)`, etc.

- **Vegetation indices (NDVI / NDRE)**
  - Computes:
    - **NDVI** = (NIR − Red) / (NIR + Red)
    - **NDRE** = (NIR − RedEdge) / (NIR + RedEdge)
  - Outputs single-band float32 GeoTIFFs aligned to the SR product.

---

## Processing Workflow Overview

1. **Environment setup**
   - Configure `PROJ_LIB` and `GDAL_DATA` from your Conda environment.
   - Add the directory containing `sixs.exe` and its Fortran DLLs to `PATH`.

2. **Reference data**
   - Specify:
     - `dem_input` – DEM for RPC_DEM orthorectification.
     - `envi_ref` – Reference ENVI mosaic (orthorectified base).
     - Convert ENVI → GeoTIFF for use as reference grid.

3. **Acquisition selection**
   - Set:
     - `process_output` (e.g. `2025_04_17_resupplied`)
     - `base_raw_neo_path` to the PMS-FS folder:
       - e.g. `.../2025_04_17_resupplied/000369391_1_1_STD_A/IMG_01_PNEO4_PMS-FS/`

4. **Tile discovery and mosaicking**
   - Automatically finds all `*_RGB_R*C*.TIF` and `*_NED_R*C*.TIF`.
   - Builds VRT mosaics (RGB + NED) and **copies RPC metadata** from the first tile into the VRT.

5. **LUT / band metadata**
   - Uses first raw tiles (R1C1) to locate LUT XMLs.
   - Extracts per-band wavelengths and labels (R, G, B, NIR, RE, OB).

6. **RPC orthorectification**
   - Runs `gdalwarp -rpc -to RPC_DEM=DEM.tif -t_srs EPSG:7853` on RGB and NED mosaics.
   - Handles both DIMAP and IMG/VRT inputs, auto-falling back to DIMAP when RPCs aren’t directly visible.

7. **Stacking**
   - Stacks orthorectified RGB + NED into a 6-band GeoTIFF.

8. **Resampling to 30 cm**
   - Resamples to 0.3 m pixel size.

9. **Clipping to reference**
   - Clips and aligns to the reference base mosaic extent and grid.

10. **AROSICS co-registration**
    - Reprojects moving image to reference grid.
    - Runs AROSICS with multiple strategies, including optional blur for more robust correlation.

11. **Atmospheric correction (Py6S)**
    - Reads solar geometry and radiometric settings from DIMAP.
    - Applies Py6S-based TOA→surface reflectance correction using full 6S inversion.
    - Outputs surface reflectance (0–1) GeoTIFF and per-band QA CSV.

12. **Band re-ordering + indices**
    - Reorders bands by wavelength, attaches band descriptions.
    - Generates NDVI and NDRE rasters.

---

## Dependencies

Core Python libraries:

- `numpy`
- `rasterio`
- `fiona`
- `opencv-python` (`cv2`) – for optional AROSICS pre-blur
- `Py6S`
- `pysolar`
- `pytz`
- `arosics`
- `PyYAML` (if you add config files)
- `gdal` / `osgeo`

External tools / environment:

- GDAL command-line tools:
  - `gdalwarp`
  - `gdalbuildvrt`
  - `gdalinfo`
- Conda (recommended) with a geospatial stack
- Working **sixs.exe** + required Fortran DLLs, with path set in:
  - `sixs_dir` in the script
  - `PATH` environment variable

---

## Installation Notes

1. Create a Conda environment (example):

   ```bash
   mamba create -n arosics_env python=3.11 gdal rasterio fiona opencv pytz -c conda-forge
   mamba activate arosics_env
   pip install arosics Py6S pysolar
