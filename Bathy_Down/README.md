## Summary
Download regional subsets of ETOPO 2022, SRTM15+, and S2Shores bathymetry directly in MATLAB, with flexible longitude conventions and MAT or netCDF output.

## Description
This script retrieves regional subsets of three global bathymetry products without downloading the full global grids. Only the requested region is transferred from the data server, which keeps downloads fast even at high resolution.

### Supported datasets

| Dataset | Resolution | Server | Saved variable | Sign |
|---|---|---|---|---|
| ETOPO 2022 bedrock elevation (NOAA NCEI) | 30 or 60 arc-sec | NCEI THREDDS (OPeNDAP) | `bed` | positive up |
| SRTM15+ V2.4 | 15 arc-sec | Rutgers ERDDAP | `bed` | positive up |
| S2Shores coastal bathymetry (CNES-LEGOS) | 30 arc-sec | AVISO/ODATIS THREDDS | `depth` | positive down |

- **ETOPO 2022:** bedrock elevation at 30 or 60 arc-second resolution.
- **SRTM15+:** supports an optional stride for coarser sampling of large regions.
- **S2Shores:** derived from Sentinel-2 wave inversion. Both the satellite-derived depth (`'raw'`) and the version blended with GEBCO 2020 (`'blended'`) are available. **An AVISO+ account is required** (see [S2Shores authentication](#s2shores-authentication)).

### Key features
- **Flexible longitude input.** Longitude may be given in either the −180 to 180 or the 0 to 360 convention, regardless of how the source dataset is stored. Regions crossing the dateline or the prime meridian are handled automatically, and the saved longitude follows the convention of the input (for example, 170 to 190).
- **Common output layout.** The same post-processing code works for every dataset.
  - MAT: data grid `[nlon × nlat]`, `bedlon`, and `bedlat` (ascending).
  - netCDF: compressed netCDF-4 with CF-style units, variable descriptions, and source metadata.
- **Sign convention in the variable name.** `bed` is elevation (positive up), while `depth` is depth below mean sea level (positive down), following the source dataset. Use `-depth` when comparing the two.
- **ERDDAP-rendered files.** SRTM15+ can also be saved as CSV, PNG, or PDF, provided the region does not cross the dataset's longitude seam.
- **Safe and readable.** Inputs are validated before any connection is made, and files are named with hemisphere tags (for example, `ETOPO2022_bedrock_60arc_22N-54N_118E-144E.mat`).

### Usage
In the section for the dataset you need, set
1. the region `[lat start, lat end, lon start, lon end]`,
2. the resolution or stride,
3. the output format (`'mat'` or `'nc'`), and
4. the destination folder,

then run that section only (`Ctrl + Enter`).

### S2Shores authentication
The AVISO THREDDS server requires a registered AVISO+ account with access to the S2Shores product. Credentials are read in the following order of priority:

1. the `username` and `password` arguments of `func_S2Shores_down_Jiuk`;
2. the environment variables `AVISO_USERNAME` and `AVISO_PASSWORD`;
3. a `.netrc` file referenced by `.dodsrc`.

Setting the environment variables in `startup.m` avoids writing credentials in the script:

    setenv("AVISO_USERNAME", "your_id");
    setenv("AVISO_PASSWORD", "your_password");

To use `.netrc` instead, create the two files below. Place `.dodsrc` in your home folder or the current working folder, write the path with **forward slashes**, and **restart MATLAB** after creating the files. This option relies on the netCDF library bundled with MATLAB and may depend on the MATLAB version.

    # .netrc
    machine tds-odatis.aviso.altimetry.fr login your_id password your_password

    # .dodsrc
    HTTP.NETRC=C:/Users/<name>/.netrc
    HTTP.COOKIEJAR=C:/Users/<name>/.dods_cookies

Credentials are used only for the request and are never written to output files.

### Notes
- ETOPO 2022 and SRTM15+ are cell-centered (pixel-registered) grids. When integer boundaries are requested, the first grid point lies half a cell inside the boundary.
- According to its data descriptor, S2Shores is most reliable at intermediate depths (10–40 m) on coasts with moderate to high wave energy. It is less reliable in very shallow intertidal zones, low-energy or fetch-limited basins, regions with strong currents, and beyond the effective sensing depth of the method. Please consult the original publication before applying it to a specific region.

## Data sources
Please cite the original datasets when using them.

- NOAA National Centers for Environmental Information (2022). ETOPO 2022 15 Arc-Second Global Relief Model. NOAA National Centers for Environmental Information. doi:10.25921/fd45-gt74. Accessed [date].
- Tozer, B., Sandwell, D. T., Smith, W. H., Olson, C., Beale, J. R., & Wessel, P. (2019). Global bathymetry and topography at 15 arc sec: SRTM15+. *Earth and Space Science*, 6(10), 1847–1864.
- Almar, R., Bergsma, E. W. J., Thoumyre, G., Giros, A., Marchesiello, P., Lemai-Chenevier, S., Artigues, S., Loyer, S., & Delvit, J.-M. (2025). Global 1-km coastal bathymetry from Sentinel-2 wave inversion using the Satellite-to-Shores (S2Shores) toolbox. *Scientific Data*, 12, 1941. doi:10.1038/s41597-025-06402-w
- Dataset: The global 1-km coastal bathymetry dataset produced by the S2Shores framework. CNES / Theia-Hydroweb Data Portal. doi:10.24400/329360/S2SHORES_COASTAL_BATHYMETRY

## Examples
The figures below show bathymetry downloaded with this script.

### ETOPO 2022 (30 arc-second)
<img src="https://github.com/user-attachments/assets/e51eb5a4-2bbe-4dff-bbed-f6e332fe5bf2" width="600"/>

### ETOPO 2022 (60 arc-second)
<img src="https://github.com/user-attachments/assets/efc30235-712b-499a-8a43-a777f841c035" width="600"/>

### SRTM15+
<img src="https://github.com/user-attachments/assets/940b7484-211b-400e-8cf1-65f5d7484548" width="600"/>
