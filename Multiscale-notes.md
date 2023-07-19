An emerging effort is to work with multiscale (aka multiresolution, aka [pyramid](https://en.wikipedia.org/wiki/Pyramid_(image_processing))) data arrays. This looks to be a promising component in an overall approach to the visualization of larger-than-memory data.

- Zarr
  - [zarr Extension proposal: multiscale arrays](https://github.com/zarr-developers/zarr-specs/issues/50)
    - continued on [image.sc](https://forum.image.sc/t/multiscale-arrays-v0-1/37930)
  - [zarr multiscale convention](https://github.com/zarr-developers/zarr-specs/issues/125)
  - ome zarr - https://github.com/ome/ome-zarr-py/issues/215
  - Allen Institute for Cell Science - Modeling's [ome zarr writer in aicsimageio has multiscale writing poc](https://github.com/AllenCellModeling/aicsimageio/pull/381)
- xarray
  - [issue about integrating xarray-datatree into xarray](https://github.com/pydata/xarray/pull/7418) - last activity Feb 2022
    - [array datatree blogpost](https://medium.com/pangeo/easy-ipcc-part-1-multi-model-datatree-469b87cf9114)
  - xarray [Feature Request: Hierarchical storage and processing in xarray](https://github.com/pydata/xarray/issues/4118) - June 2020
  - [xarray-multiscale](https://github.com/JaneliaSciComp/xarray-multiscale) - scalable multiscale image pyramids in python (by HHMI folks)
- [Carbonplan - ndpyramid](https://github.com/carbonplan/ndpyramid) - A small utility for generating ND array pyramids using Xarray and Zarr.

- [Dask working on blogpost](https://github.com/dask/dask-blog/issues/141)

- [spatial-image/multiscale-spatial-image](https://github.com/spatial-image/multiscale-spatial-image) - Generate a multiscale, chunked, multi-dimensional spatial image data structure that can serialized to [OME-NGFF](https://ngff.openmicroscopy.org/). Each scale is a scientific Python [Xarray](https://xarray.pydata.org/en/stable/) [spatial-image](https://github.com/spatial-image/spatial-image) [Dataset](https://docs.xarray.dev/en/stable/generated/xarray.Dataset.html), organized into nodes of an Xarray [Datatree](https://xarray-datatree.readthedocs.io/en/latest/).