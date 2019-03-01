The ALEXI rapid eval tool is designed to use a specific set of data

* ALEXI data: the rapid eval tool is designed to read in raster files containing ET data. This can either come in the form of geotiff files or binary files with associated ENVI headers. All raster data should abide by the naming convension `<File_Prefix>_yyyyddd`, otherwise, the tool will not be able to find any of the files.
    * The tool assumes that the raster files are right-side-up unless told otherwise. Use the `-f` input option if your files are upside down.

* Fluxnet data: the tool is designed to work with the fluxnet daily dataset. The data should be in the same format as when it was downloaded from http://fluxnet.fluxdata.org, but with the file names changed to reflect the relevant site IDs. For example, the file `FLX_US-AR1_FLUXNET2015_SUBSET_DD_2009-2012_1-3.csv` should be renamed to `US-AR1.csv.`

