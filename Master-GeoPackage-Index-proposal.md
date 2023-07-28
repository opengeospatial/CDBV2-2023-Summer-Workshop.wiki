# GeoPackage deterministic hierarchical tiles grouping & indexing extension

## Dependencies

[2DTMS Extension](https://gitlab.com/imagemattersllc/ogc-vtp2/-/blob/master/extensions/14-tile-matrix-set.adoc)

## SQL Create statement

```SQL
CREATE TABLE gpkgext_hierarchical_gpkg_index(
   content_table REFERENCES gpkgext_contents(table_name),
   package_name STRING,
   package_groupLevels INTEGER,
   package_maxLevel INTEGER,
   tileMatrixSet INTEGER REFERENCES gpkgext_tile_matrix_set(id),
   geoDataClassURI STRING,
   layer_maxLevel INTEGER
)
```

## Definitions

- A _*level*_ corresponds to a 2DTMS Tile Matrix
- A _*package*_ represents a single GeoPackage that may contain a single or multiple data layers, for all zoom levels or for a particular grouping of zoom levels, or untiled vector data (in Features table).
- A _*GeoDataClass*_ (previously called a _Stylable Layer Set_) is a URI which has an associated schema (consisting of specific data layers, each with a schema defining specific fields and associated semantics); can be any type of geospatial data (coverage, vector features, 3D models...)

## Fields

| Name | Description |
| ---  | ---         |
| `content_table` | entry in the `gpkgext_contents` table of the data layers of each; The `gpkgext_contents` will exist in the master GeoPackage, but the individual tiles table will be dummy tables with no actual entry if the data is stored externally in the geopackages grouping tiles |
| `package_name`| name of the package in which this data layer is stored, NULL if things are stored in this master GeoPackage file (only valid is `package_groupLevels` is 0) |
| `package_groupLevels`| number of levels to group together, starting from `package_maxLevel` down towards 0; 0 means the package is stored in a single GeoPackage file|
| `package_maxLevel`| maximum level used for building tile pyramids (and thus GeoPackage filenames)|
| `tileMatrixSet`| The TileMatrixSet entry from [2DTMS GeoPackage extension](https://gitlab.com/imagemattersllc/ogc-vtp2/-/blob/master/extensions/14-tile-matrix-set.adoc)|
| `geoDataClassURI`| The [GeoDataClass](https://github.com/opengeospatial/styles-and-symbology/issues/12) identifying the data layer (see table to define below)|
| `layer_maxLevel`| the maximum level for this data layer; this may be greater than the `package_groupLevels` to allow for insets, in which case the insets will be stored in the package of the most detailed zoom level|

NOTE: For vector tiles, the content table could contain multiple related data layers which together have a single GeoDataClass and are stored together in MVT or WKBC blobs supporting multiple collections, or it may be individual data layers -- we would need to decide whether CDB Vector GeoDataClasses should be individual and/or multi-layer. When not using tiles, each entry needs its own table, so this would require individual GeoDataClasses per vector layer. Loading multiple vector layers that will be shown together (like OSM data layer) can perform better, so we need to consider this.

## CDB 2.x GeoDataClasses

(This should cover all datasets to be inherited from https://docs.ogc.org/is/15-113r6/15-113r6.html)

NOTE: `[ogc-geodataclass:cdb-elevation]` is a safe-CURIE abbreviation of http://opengis.net/def/geodataclass/OGC/0/cdb-elevation .

| GeoDataClass (safe CURIE) | CDB 1 Dataset Code | CDB 1 CS1 | CDB 1 CS2  |
| ---                       | ---                | ---       | ---       |
| [ogc-geodataclass:cdb-elevation] | 001 | 001 |   |
| [ogc-geodataclass:cdb-imagery] | 004 |001 | |
| [ogc-geodataclass:cdb-ManMade_3DModels] | 100 | 001 | |
| [ogc-geodataclass:cdb-ManMade_Instanced3DModels] | 101 | 001 | |
| [ogc-geodataclass:cdb-Trees_Instanced3DModels] | 101 |  003 | |
| [ogc-geodataclass:cdb-Airport_Lights] | 101 | 004 | 001 |
| [ogc-geodataclass:cdb-RoadNetwork_Lines] | 201| 002| 003 | |
| [ogc-geodataclass:cdb-Hydrography_Polygons] | 204| 002| 005 |

NOTE: The Corona Bridge was in _ManMade_Instanced3DModels_ in the last version of the San Diego dataset, but should probably go into _ManMade_3DModels_? (there's only one)

## Data

The medium resolution imagery layer from previous sprint CDB export: https://data.ogc.org/2020/11/ImageryMedium.7z

The cdb.json from previous sprint for the above: https://portal.ogc.org/files/?artifact_id=95345

## Master GeoPackage (index)

A new `SanDiego.gpkg` master GeoPackage for those GeoPackages that replaces the above _cdb.json_ should therefore contain a `gpkgext_hierarchical_gpkg_index` table that looks like this:

| content_table               | package_name| package_groupLevels | package_maxLevel | tileMatrixSet | geoDataClassURI   |layer_maxLevel  |
| ---                         | ---         | ---                 | ---              | ---           | ---               | ---            |
| tiles_Elevation             | Elevation            | 6                   | 16               | 1 (GGG)       | [ogc-geodataclass:cdb-elevation] | 16 |
| tiles_Imagery               | Imagery              | 7                   | 18               | 1 (GGG)       | [ogc-geodataclass:cdb-imagery]   | 18 |
| tiles_ManMade_3DModels      | Buildings            | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-ManMade_3DModels]   | 13 |
| tiles_ManMade_Instanced3DModels      | CoronadoBridge            | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-ManMade_Instanced3DModels]   | 12 |
| tiles_Trees_Instanced3DModels      | Trees       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-Trees_Instanced3DModels]   | 12 |
| tiles_Airport_Lights      | AirportLights       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-AirportLights]   | 8 |
| tiles_RoadNetwork_Lines      | Roads       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-RoadNetwork_Lines]   | 16|
| tiles_Hydrography_Polygons      | Hydrography       | 0                   | NULL             | 1 (GGG)       | [ogc-geodataclass:cdb-Hydrography_Polygons]   | 16|

This should correctly index the data above and the other layers in https://portal.ogc.org/modules/files/details.php?m=files&artifact_id=95320 (_SeparateLayers configuration_), following the same GeoPackage file naming conventions detailed in 
https://github.com/sofwerx/cdb2-eng-report/blob/master/11-tiling-coverages.adoc#proposed-levels-of-detail-grouping .

It should also be possible to use the above approach to configure the [One Package](https://portal.ogc.org/modules/files/details.php?m=files&artifact_id=95365) approach (all of the different datasets in the same GeoPackages, but using tile LOD groupings), or the [everything in a single GeoPackage](https://portal.ogc.org/modules/files/details.php?m=files&artifact_id=95367) (no tiles grouping for anything) approach as well.