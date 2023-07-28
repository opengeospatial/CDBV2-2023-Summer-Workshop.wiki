# WKB Collection

| Field | Type | Size |
| ------ | ------ | ----- |
| Endianness | 0: big, 1: little | 1 byte |
| Coordinate Type | 1: Z, 2: M (bits) | 1 byte |
| Geometry Type | 1: (multi)point, 2: (multi)linestring, 3: (multi)polygon | 2 bytes |
| Feature Count | uint32 | 4 bytes |
| **Feature Table** (one entry per feature) |  |  |
| Feature ID | uint64    | 8 bytes|
| Offset from start | uint64    | 8 bytes|
| **# Features with artificial segments** | uint32 | 4 bytes |
| **Artificial Segments Table** (for each feature with artificial segment) |  | |
| # Artificial segments | uint32 | 4 bytes |
| (Multi)Polygon: _**For Each artificial segment**_ |  | |
| Polygon index | uint32 | 4 bytes |
| Contour index | uint32 | 4 bytes |
| Artificial **_From_** Point index | uint32 | 4 bytes |
| Artificial **_To_** Point index | uint32 | 4 bytes |
| (Multi)LineString : _**For Each artificial segment**_ |  | |
| LineString index | uint32 | 4 bytes |
| Artificial **_From_** Point index | uint32 | 4 bytes |
| Artificial **_To_** Point index | uint32 | 4 bytes |
| **Feature Geometry** (for each feature) |  | |
| Encoded geometry | [Well-known binary](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry#Well-known_binary) ([Simple Feature Access](https://portal.ogc.org/files/?artifact_id=25355) / Section 8)| |

NOTE: A client that does not understand or care about artificial segments information will simply skip over it with the feature table offsets.
