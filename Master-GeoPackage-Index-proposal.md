# GeoPackage deterministic hierarchical tiles grouping & indexing extention

## SQL Create

`CREATE TABLE gpkgext_hierarchical_gpkg_index(content_table REFERENCES gpkgext_contents table_name, package_name STRING, package_groupLevels integer, package_maxLevel integer, tileMatrixSet INTEGER REFERENCES gpkgext_tile_matrix_set, geoDataClassURI STRING, layer_maxLevel INTEGER)`

## Definitions

- A _*level*_ corresponds to a 2DTMS Tile Matrix
- A _*package*_ represents a single GeoPackage that may contain a single or multiple data layer, for all zoom levels or for a particular grouping of zoom levels, or untiled vector data (in Features table).
- A _*GeoDataClass*_ is a URI which has an associated schema (consisting of specific data layers, each with a schema defining specific fields and associated semantics); can be any type of geospatial data (coverage, vector features, 3D models...)

## Fields

- `content_table`: entry in the `gpkgext_contents` table of the data layers of each; The `gpkgext_contents` will exist in the master GeoPackage, but the individual tiles table will be dummy tables with no actual entry if the data is stored externally in the geopackages grouping tiles
- `package_name`: name of the package in which this data layer is stored, NULL if things are stored in this master GeoPackage file (only valid is `package_groupLevels` is 0)
- `package_groupLevels`: number of levels to group together, starting from `package_maxLevel` down towards 0; 0 means the package is stored in a single GeoPackage file
- `package_maxLevel`: maximum level to used for building tile pyamids (and thus GeoPackage filenames)
- `tileMatrixSet`: The TileMatrixSet entry from [2DTMS GeoPackage extension](https://gitlab.com/imagemattersllc/ogc-vtp2/-/blob/master/extensions/14-tile-matrix-set.adoc)
- `geoDataClassURI`: The [GeoDataClass](https://github.com/opengeospatial/styles-and-symbology/issues/12) identifying the data layer (see table to define below)
- `layer_maxLevel`: the maximum level for this data layer; this may be greater than the `package_groupLevels` to allow for insets, in which case the insets will be stored in the package of the most detailed zoom level

NOTE: For vector tiles, the content table could contain multiple related data layers which together have a single GeoDataClass and are stored together in MVT or WKBC blobs supporting multiple collections, or it may be individual data layers -- we would need to decide whether CDB Vector GeoDataClasses should be individual and/or multi-layer. When not using tiles, each entry needs its own table, so this would require individual GeoDataClasses per vector layer. Loading multiple vector layers that will be shown together (like OSM data layer) can perform better, so we need to consider this.

## CDB 2.x GeoDataClasses

(This should cover all datasets to be inherited from https://docs.ogc.org/is/15-113r6/15-113r6.html)

NOTE: `[ogc-geodataclass:cdb-elevation]` is a safe-CURIE abbreviation of http://opengis.net/def/geodataclass/OGC/0/cdb-elevation .

- [ogc-geodataclass:cdb-elevation] (CDB1 Dataset Code: 001, CS1: 001)
- [ogc-geodataclass:cdb-imagery] (CDB1 Dataset Code: 004, CS1: 001)
- [ogc-geodataclass:cdb-ManMade_3DModels] (CDB1 Dataset Code: 100, _GSFeature_, "non-instanced" 3D models)
- [ogc-geodataclass:cdb-ManMade_Instanced3DModels] (CDB1 Dataset Code: 101, CS1: 001 _GTFeature_, "instanced" 3D models, CS1: 1) -- the Corona Bridge was in here in San Diego Dataset, but should probably go into ManMade_3DModels? (there's only one)
- [ogc-geodataclass:cdb-Trees_Instanced3DModels] (CDB1 Dataset Code: 101, CS1: 003, _GTFeature_, "instanced" 3D models)
- [ogc-geodataclass:cdb-Airport_Lights] (CDB1 Dataset Code: 101, CS1: 004, CS2: 001)
- [ogc-geodataclass:cdb-RoadNetwork_Lines] (CDB1 Dataset Code: 201, CS1: 002, CS2: 003)
- [ogc-geodataclass:cdb-Hydrography_Polygons] (CDB1 Dataset Code: 204, CS1: 002, CS2: 005)

## Data

The medium resolution imagery layer from previous sprint CDB export: https://data.ogc.org/2020/11/ImageryMedium.7z

The cdb.json from previous sprint for the above: https://portal.ogc.org/files/?artifact_id=95345

## MasterGeoPackage

A new `SanDiego.gpkg` master dataset for those GeoPackages that replaces the above _cdb.json_ should therefore contain a `gpkgext_hierarchical_gpkg_index` table that looks like this:

| content_table               | package_name| package_groupLevels | package_maxLevel | tileMatrixSet | geoDataClassURI   |layer_maxLevel 
| ---                         | ---         | ---                 | ---              | ---           | ---               | ---
| tiles_Elevation             | Elevation            | 6                   | 16               | 1 (GGG)       | [ogc-geodataclass:cdb-elevation] | 16
| tiles_Imagery               | Imagery              | 7                   | 18               | 1 (GGG)       | [ogc-geodataclass:cdb-imagery]   | 18
| tiles_ManMade_3DModels      | Buildings            | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-
ManMade_3DModels]   | 13

| tiles_ManMade_Instanced3DModels      | CoronadoBridge            | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-ManMade_Instanced3DModels]   | 12

| tiles_Trees_Instanced3DModels      | Trees       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-Trees_Instanced3DModels]   | 12

| tiles_Airport_Lights      | AirportLights       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-AirportLights]   | 8

| tiles_RoadNetwork_Lines      | Roads       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-
RoadNetwork_Lines]   | 16

| tiles_Hydrography_Polygons      | Hydrography       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-
Hydrography_Polygons]   | 16

