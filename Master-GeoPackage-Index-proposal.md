CREATE TABLE gpkgext_big_dataset_index(content_identifier REFERENCES gpkgext_contents table_name, package_name STRING, package_groupLOD integer, package_maxLOD integer, tileMatrixSet reference tms extension?, geoDataClassURI STRING, layer_maxLOD INTEGER)

content_identifier REFERENCES gpkgext_contents table_name,
package_name STRING,
package_groupLOD integer,
package_maxLOD integer,
tileMatrixSet reference tms extension?,
geoDataClassURI STRING,
layer_maxLOD INTEGER)