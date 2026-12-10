# Grid Extension Specification <!-- omit in toc -->

- **Title:** Grid
- **Identifier:** <https://stac-extensions.github.io/grid/v1.1.0/schema.json>
- **Field Name Prefix:** grid
- **Scope:** Item
- **Extension [Maturity Classification](https://github.com/radiantearth/stac-spec/tree/master/extensions/README.md#extension-maturity):** Pilot
- **Owners**: @philvarner, @drwelby

---

- [Item Properties Fields](#item-properties-fields)
  - [Additional Field Information](#additional-field-information)
    - [grid:code](#gridcode)
      - [Military Grid Reference System (MGRS)](#military-grid-reference-system-mgrs)
      - [MODIS Sinusoidal Tile Grid](#modis-sinusoidal-tile-grid)
      - [Worldwide Reference System (WRS-1)](#worldwide-reference-system-wrs-1)
      - [Worldwide Reference System (WRS-2)](#worldwide-reference-system-wrs-2)
      - [Digital Orthophoto Quadrangle](#digital-orthophoto-quadrangle)
      - [Digital Orthophoto Quarter Quadrangle](#digital-orthophoto-quarter-quadrangle)
      - [Maxar ARD Tile Grid](#maxar-ard-tile-grid)
      - [EASE-DGGS](#ease-dggs)
      - [Copernicus Digital Elevation Model Grid](#copernicus-digital-elevation-model-grid)
      - [EEA Reference Grid](#eea-reference-grid)
      - [Major TOM Grid](#major-tom-grid)
      - [TanDEM-X DEM Tile Grid](#tandem-x-dem-tile-grid)
      - [AdV Tile Grid](#adv-tile-grid)
      - [SPOT Reference Grid (GRS)](#spot-reference-grid-grs)
      - [Planet Mosaic Quad Grid](#planet-mosaic-quad-grid)
      - [Planet Ortho Tile Grid](#planet-ortho-tile-grid)
- [Contributing](#contributing)
- [Running tests](#running-tests)
- [Grid Maps](#grid-maps)
  - [Landsat (WRS2)](#landsat-wrs2)
  - [Sentinel-2 (MGRS)](#sentinel-2-mgrs)
  - [Copernicus DEM (CDEM)](#copernicus-dem-cdem)
  - [NAIP (DOQQ)](#naip-doqq)
  - [TanDEM-X DEM (TDM)](#tandem-x-dem-tdm)

This document explains the Grid Extension to the [SpatioTemporal Asset Catalog](https://github.com/radiantearth/stac-spec) (STAC) specification.

The purpose of the Grid Extension is to provide fields related to gridded data products.

There are two main uses of the `grid:code` field defined in this specification. Both are
primarily for use in supporting a path for a user exploring a dataset from a UI where there
are too many results to display individually, where the user must first be presented with
summary / aggregated data, and then drill down to individual items.

The first
is that it allows for precise aggregation in a STAC API implementation of Items that cover
the same grid area. The STAC API [Aggregation Extension](https://github.com/radiantearth/stac-api-spec/pull/36)
is a work-in-progress, but will eventually support aggregating over this field.

The second aspect is that it helps for display to a user when a gridded dataset has Items
that have slightly different footprints for Items over the same grid square. For example,
Landsat 8 scenes for the same path/row grid square are often off by a few pixels from each
other, which makes them not match exactly. Some products with grids that are significantly
different from EPSG:4326 have footprints that are far from a square after reprojection, such
how MODIS sinusoidal grid squares become increasingly curved as they move away from the
equator and meridan. This can make the GeoJSON Polygon large, as more points must be added to
maintain an accurate reprojected shape. With a grid code defined for an Item, a UI could have
a pre-determined geometry at a reasonable resolution for that grid square, and display it
once for each all the Items in that grid square.

- Examples:
  - [Item example](examples/item.json): Shows the basic usage of the extension in a STAC Item
- [JSON Schema](json-schema/schema.json)
- [Changelog](./CHANGELOG.md)

## Item Properties Fields

| Field Name | Type   | Description                                                                 |
| ---------- | ------ | --------------------------------------------------------------------------- |
| grid:code  | string | **REQUIRED**. The identifier for the grid element associated with the Item. |

### Additional Field Information

#### grid:code

The field `grid:code` defines a unique value for each grid square in a gridding. The code
will be of the form `{grid designation}-{grid square code}`, where the grid designation is a
short alphanumeric code for the grid (e.g., MGRS) and code is a short encoded value for a
specific grid square. The encoded value for the square should consist of alphanumeric
characters, underscore (`_`) (preferred separator), minus sign (`-`), or dot (`.`).
Letters should be uppercase unless the format of the grid defines otherwise
(e.g., the resolution `100km` in the EEA Reference Grid).
Numeric components have the fixed width given for the grid and are padded with leading zeros,
so that each grid square has exactly one code.

The grid code values below are recommended for these products. Implementers may also devise
proprietary systems for their own griddings.

##### Military Grid Reference System (MGRS)

- *Format String*: `MGRS-{grid zone designator}{latitude band}{square}`
- *Examples*: MGRS-35NKA, MGRS-35NKA1234, MGRS-35NKA123456, MGRS-35NKA12345678, MGRS-35NKA1234567890
- *Components*:
  - `grid zone designator`: UTM grid zone, two digits, e.g., `01` or `35`
  - `latitude band`: latitude band, lettered C-X (omitting the letters "I" and "O")
  - `square`: a pair of letters designating one of the 100km side grid squares within the grid
    zone and latitude band square, and optionally either 2, 4, 6, 8, or 10 additional digits
- *Products*: Sentinel-2
- *Reference*: <https://en.wikipedia.org/wiki/Military_Grid_Reference_System>
- *Related Extensions*: <https://github.com/stac-extensions/mgrs>

##### MODIS Sinusoidal Tile Grid

- *Format String*: `MSIN-{horizontal}{vertical}`
- *Examples*: MSIN-2506, MSIN-0008
- *Components*:
  - `horizontal`: horizontal tile number, two digits (`00` to `35`)
  - `vertical`: vertical tile number, two digits (`00` to `17`)
- *Products*: many MODIS products, including MCD43A4, MxD11A1, and MxD13A1
- *Reference*: <https://modis-land.gsfc.nasa.gov/MODLAND_grid.html>

##### Worldwide Reference System (WRS-1)

- *Format String*: `WRS1-{path}{row}`
- *Example*: WRS1-097073
- *Components*:
  - `path`: path number for nominal satellite orbital track, three digits
  - `row`: latitudinal center line of a frame of imagery, three digits
- *Products*: Landsat 1-3
- *Reference*: <https://landsat.gsfc.nasa.gov/about/the-worldwide-reference-system/>

##### Worldwide Reference System (WRS-2)

- *Format String*: `WRS2-{path}{row}`
- *Example*: WRS2-097073
- *Components*:
  - `path`: path number for nominal satellite orbital tracks, three digits
  - `row`: latitudinal center line of a frame of imagery, three digits
- *Products*: Landsat 4, 5, 7, 8, and 9
- *Reference*: <https://landsat.gsfc.nasa.gov/about/the-worldwide-reference-system/>

##### Digital Orthophoto Quadrangle

Represents one U.S. Geological Survey (USGS) 7.5-minute quadrangle.
The names are based on that of the 7.5-minute quad.

- *Format String*: DOQ-{quadrangle}
- *Example*: DOQ-3510836
- *Components*:
  - `quadrangle`: code for the 7.5-minute quad
- *Products*: early USGS digital aerial photographs and satellite images
- *Reference*: <https://en.wikipedia.org/wiki/Digital_orthophoto_quadrangle>

##### Digital Orthophoto Quarter Quadrangle

Represents one U.S. Geological Survey (USGS) 7.5-minute quadrangle. The Digital Orthophoto
Quarter Quadrangle (DOQQ) represents one quarter of the quadrangle. The names are based on
that of the 7.5-minute quad, followed by NE, NW, SW, or SE for the DOQQ.

- *Format String*: `DOQQ-{quadrangle}{quarter}`
- *Example*: DOQQ-3510836SE
- *Components*:
  - `quadrangle`: code for the 7.5-minute quad
  - `quarter`: NW, NE, SE, SW
- *Products*: NAIP
- *Reference*: <https://en.wikipedia.org/wiki/Digital_orthophoto_quadrangle>

##### Maxar ARD Tile Grid

- *Format String*: `MXRA-Z{zone}-{quadkey}`
- *Example*: MXRA-Z14-120200003323
- *Components*:
  - `zone`: UTM zone
  - `quadkey`: 12-digit quadkey identifier
- *Products*: Maxar ARD images and derivatives
- *Reference*: [Maxar ARD Documentation](https://ard.maxar.com/docs/about/#the-maxar-data-grid)

##### EASE-DGGS

- *Format String*: `EASE-DGGS-L{level}.{row-column for each level}`
- *Example*: EASE-DGGS-L0.405963, EASE-DGGS-L6.405963.33.22.22.99.99.99
- *Components*:
  - `level`: Grid refinement level. Ranges from 0 to 6 with 6 being the most granular level.
  - `row-column for each level`: Grid cell row-column for each level in ascending level order (level 0 first), separated by ".".
- *Products*: unknown
- *Reference*: <https://www.tandfonline.com/doi/pdf/10.1080/20964471.2021.2017539>

##### Copernicus Digital Elevation Model Grid

- *Format String*: `CDEM-{northing}{easting}`
- *Example*: CDEM-S90W178
- *Components*:
  - `northing`: `N` or `S` followed by the latitude in whole degrees, two digits, e.g., `S50` or `N00`.
  - `easting`: `E` or `W` followed by the longitude in whole degrees, three digits, e.g., `W125` or `E006`.
- *Notes*: Each grid square is a 1° × 1° tile. The code refers to the lower left (south-west)
  corner of the tile, as in the tile names of the Copernicus DEM (e.g., `N00_00_E006_00`).
- *Products*: Copernicus DEM GLO-30, GLO-90, and EEA-10 products in DGED format
- *Reference*: [Copernicus DEM Product Handbook](https://dataspace.copernicus.eu/sites/default/files/media/files/2024-06/geo1988-copernicusdem-spe-002_producthandbook_i5.0.pdf)

##### EEA Reference Grid

- *Format String*: `EEA-{resolution}{easting}{northing}`
- *Example*: EEA-100kmE31N36
- *Components*:
  - `resolution`: Recommended grid resolutions are `100m`, `1km`, `10km` and `100km`.
    Alternatively, `25m` or `250m` resolution can be used for analysis purposes,
    where the standard `100m` or `1km` grid cell size is not appropriate.
    The resolution is denoted in meter (`m`) for cell sizes below 1000 meters and
    kilometre (`km`) for cell sizes from 1000 meters and above.
  - `northing` and `easting`: Reflects the distance of the lower left grid cell corner
    from the false origin of the CRS. In order to reduce the length of the string,
    Easting (`E`) and Northing (`N`) values are divided by $10^n$
    (where $n$ is the number of zeros in the cell size value).
- *Products*: CLMS datasets, e.g. CLMS High Resolution Layer Tree Cover and Forests
- *Reference*: [About the EEA reference grid, Hermann Peifer, EEA, September 2011](https://www.eea.europa.eu/data-and-maps/data/eea-reference-grids-1/about-the-eea-reference-grid/eea_reference_grid_v1.pdf/at_download/file)

##### Major TOM Grid

- *Format String*: `MAJORTOM-{scale}-{row}_{column}`
- *Example*: MAJORTOM-10-922D_249L
- *Components*:
  - `scale`: Scale of the grid in kilometers, 10 kilometer grid (`10`) is most commonly used.
  - `row`: Row component of the cell identifier.
    For example, `10U` is 10th row up and `922D` is 922nd row down with respect to 0 degrees.
    See the paper for more details.
  - `column`: Column component of the cell identifier.
    For example, `249L` is 249th cell to the left and `23R` is 23rd cell to the right with respect to 0 degrees.
    See the paper for more details.
- *Products*: Major TOM Datasets
- *Reference*:
  - [Paper](https://arxiv.org/abs/2402.12095)
  - [GitHub repository](https://github.com/ESA-PhiLab/Major-TOM)

##### TanDEM-X DEM Tile Grid

- *Format String*: `TDM-{northing}{easting}`
- *Examples*: TDM-N50E011, TDM-N61E016, TDM-N80E012
- *Components*:
  - `northing`: `N` or `S` followed by the latitude in whole degrees, two digits, e.g., `S50` or `N00`.
  - `easting`: `E` or `W` followed by the longitude in whole degrees, three digits, e.g., `W018` or `E006`.
- *Notes*: Each grid square is 1° high. Its width depends on the latitude:
  1° between 60° S and 60° N, 2° between 60° and 80° N/S, and 4° between 80° and 90° N/S.
  The code refers to the lower left (south-west) corner of the tile, as in the tile names of the
  TanDEM-X products (e.g., `TDM1_DEM__30_N61E016`).
  As the code gives the south-west corner, the 1° wide tiles are `N00` to `N59` and `S01` to `S60`,
  the 2° wide tiles `N60` to `N79` and `S61` to `S80`, and the 4° wide tiles `N80` to `N89` and `S81` to `S90`.
  The tiles are the same for all pixel spacings of the products (0.4, 1 and 3 arcseconds).
  The longitude of 2° wide tiles is a multiple of 2 and the longitude of 4° wide tiles is a multiple of 4,
  e.g., `TDM-N61E016` covers 16° E to 18° E and there is no tile `TDM-N61E017`.
  This differs from the Copernicus DEM grid (`CDEM`), which has 1° × 1° tiles at all latitudes.
- *Products*: TanDEM-X DEM (12 m, 30 m, 90 m), TanDEM-X DEM 2020, TanDEM-X 30m Edited DEM,
  TanDEM-X Forest/Non-Forest Map
- *Reference*: [TanDEM-X DEM Products Specification Document, section 4.4.3](https://elib.dlr.de/223711/1/TD-GS-PS-0021_DEM-Product-Specification_v4.0.pdf)

##### AdV Tile Grid

The tile grid of the Working Committee of the Surveying Authorities of the States of the
Federal Republic of Germany (AdV) for official raster and point cloud data, e.g., digital orthophotos.

- *Format String*: `ADV-{zone}_{easting}_{northing}_{size}`
- *Examples*: ADV-32_642_5648_1, ADV-33_250_5886_1, ADV-32_304_5674_2
- *Components*:
  - `zone`: UTM zone of the CRS ETRS89 / UTM, two digits, `32` (EPSG:25832) or `33` (EPSG:25833)
  - `easting`: easting of the lower left corner in kilometres, three digits
  - `northing`: northing of the lower left corner in kilometres, four digits
  - `size`: edge length of the tile in kilometres, one digit, `1` or `2`
- *Notes*: Tiles are 1 km × 1 km, aligned to whole kilometres, or 2 km × 2 km, aligned to
  even kilometres. The code refers to the lower left (south-west) corner of the tile.
  The components equal the tile key in the AdV file names,
  e.g., `dop20rgbi_32_642_5648_1_th_2024` becomes `ADV-32_642_5648_1`.
- *Products*: Digital orthophotos (DOP), digital terrain and surface models (DGM, DOM)
  and 3D measurement data of the German state survey agencies
- *Reference*:
  - [AdV product and quality standard for digital orthophotos, version 4.1, section 3.7 (German)](https://www.adv-online.de/sites/default/files/documents/2026-04/PQS_DOP.pdf)
  - [AdV product and quality standard for digital terrain models, version 3.3, section 3.5 (German)](https://www.adv-online.de/sites/default/files/documents/2026-07/PQS_DGM_V3.3_2025-03-27.pdf)

##### SPOT Reference Grid (GRS)

- *Format String*: `SPOTGRS-{K}_{J}`
- *Examples*: SPOTGRS-597_276, SPOTGRS-090_353
- *Components*:
  - `K`: column number, written with 3 digits (zero-padded).
    Outside the polar zones, the columns follow the SPOT reference tracks N (1 to 369):
    column K = 2N-1 is west of track N and column K = 2N is east of it, so K goes from 001 to 738.
  - `J`: row number, written with 3 digits (zero-padded).
    Outside the polar zones, the rows are parallels, numbered from north to south from 200 to 500.
    The north and south polar zones (beyond 71.7°) use a separate grid of nodes about 26 km apart,
    centred on K = 100, J = 100 (north pole) and K = 100, J = 600 (south pole).
- *Notes*: A scene gets the K and J of the grid node nearest to its centre.
  A scene shifted along the track (SAT scene) keeps the K and J of its node;
  the shift is not part of the grid code.
- *Products*: SPOT 1 to 5 scenes, for example the SPOT World Heritage archive of CNES
- *Reference*: SPOT Image, *Grille de Référence SPOT* (SI/GP/86.0005, annex 1),
  available with the SPOT product specifications on the
  [SPOT World Heritage documentation page](https://regards.cnes.fr/user/swh/modules/54)
- *Related Extensions*: <https://github.com/CNES/spot-stac-extension>

##### Planet Mosaic Quad Grid

The Web Mercator grid of the quads in which Planet delivers its basemaps and mosaics
(e.g., PlanetScope surface reflectance mosaics).

- *Format String*: `PLQ-L{level}-{size}-{x}E-{y}N`
- *Example*: PLQ-L15-4096-1107E-1360N
- *Components*:
  - `level`: zoom level of the mosaic, two digits (e.g., `15` for standard mosaics, `16` for higher-resolution mosaics)
  - `size`: quad size in pixels, without padding (e.g., `4096` or `2048`), as given by the mosaic (`grid.quad_size` in Planet's Basemaps API)
  - `x`: quad column, zero-padded to at least four digits, increasing from west to east, starting at `0000` at 180° W
  - `y`: quad row, zero-padded to at least four digits, increasing from **south** to north,
    starting at `0000` at the southern edge of the grid
- *Notes*: The grid is defined in WGS 84 / Pseudo-Mercator (EPSG:3857), which spans
  −20037508.342789244 to 20037508.342789244 m on both axes.
  The pixel size is 40075016.685578488 / (256 × $2^{level}$) m (4.7773 m at level 15) at the equator.
  The quad size varies per mosaic, so the same `level`, `x` and `y` denote different areas for different sizes.
  A quad has `size` × `size` pixels, so there are $2^{level} × 256 / size$ quads per axis (2048 at level 15 with 4096 pixels).
  The south-west corner of a quad, in metres, is
  x = −20037508.342789244 + x × size × pixel size and y = −20037508.342789244 + y × size × pixel size.
  A quad covers the same area as the XYZ tile of zoom $level − \log_2(size / 256)$
  (e.g., `11` for a level-15 mosaic with 4096 pixels) with column `x` and row (quads per axis − 1 − `y`)
  (counted from the north).
  Apart from the quad size, the code follows the names of Planet's quad downloads, e.g. `L15-1107E-1360N.tif`.
  Planet's API identifies a quad within a mosaic as `{x}-{y}` (e.g., `1107-1360`) without zero-padding or level.
- *Products*: Planet Basemaps and Mosaics, e.g. PlanetScope Normalized Surface Reflectance Mosaics
- *Reference*:
  - [Planet Mosaics documentation](https://docs.planet.com/data/imagery/mosaics/)
  - [PlanetScope Mosaics Technical Specification](https://docs.planet.com/data/imagery/mosaics/techspec/)

##### Planet Ortho Tile Grid

The fixed UTM tile grid of the RapidEye and PlanetScope Ortho Tile products, originally defined
as the RapidEye Tile Grid.

- *Format String*: `PLOT-{zone}{row}{column}`
- *Examples*: PLOT-3159121, PLOT-0547904
- *Components*:
  - `zone`: UTM zone, two digits (`01` to `60`)
  - `row`: tile row, three digits (`001` to `780`), increasing from south to north
  - `column`: tile column, two digits (`01` to `29`), increasing from west to east
- *Notes*: The grid is defined by tile centres 24 km apart. Each tile extends 500 m beyond its
  24 km × 24 km cell on every side, so it covers 25 km × 25 km and overlaps each adjacent tile by 1 km.
  The centre of a tile in WGS 84 / UTM zone `{zone}` north (EPSG:326{zone}), in metres, is
  x = 500000 + (column − 15) × 24000 + 12000 and y = (row − 391) × 24000 + 12000.
  y has no false northing and is negative south of the equator; add 10000000 for EPSG:327{zone}.
  Planet writes zones 1 to 9 without a leading zero in its tile ids (e.g., `547904`),
  the grid code always uses two digits (e.g., `PLOT-0547904`).
- *Products*: RapidEye Ortho Tile (L3A, `REOrthoTile`), PlanetScope Ortho Tile (`PSOrthoTile`)
- *Reference*: [Planet Imagery Product Specifications, Appendix B - Tile Grid Definition](https://assets.planet.com/docs/Planet_Combined_Imagery_Product_Specs_letter_screen.pdf)

## Contributing

All contributions are subject to the
[STAC Specification Code of Conduct](https://github.com/radiantearth/stac-spec/blob/master/CODE_OF_CONDUCT.md).
For contributions, please follow the
[STAC specification contributing guide](https://github.com/radiantearth/stac-spec/blob/master/CONTRIBUTING.md) Instructions
for running tests are copied here for convenience.

## Running tests

The same checks that run as checks on PR's are part of the repository and can be run locally to verify that changes are valid.
To run tests locally, you'll need `npm`, which is a standard part of any [node.js installation](https://nodejs.org/en/download/).

First you'll need to install everything with npm once. Just navigate to the root of this repository and on
your command line run:

```bash
npm install
```

Then to check markdown formatting and test the examples against the JSON schema, you can run:

```bash
npm test
```

This will spit out the same texts that you see online, and you can then go and fix your markdown or examples.

If the tests reveal formatting problems with the examples, you can fix them with:

```bash
npm run format-examples
```

## Grid Maps

This describes how to generate files that define the mapping from a grid code to
a geometry / footprint. The intention with these files is that they are used in
a web UI for displaying the footprint of a scene from a grid id, typically in
conjunction with the STAC API Aggregation Extension.

Because these files are intended to be downloaded by a web UI, creating a file that
is as small as possible is a primary concern. Compression (via either gzip or
brotli) is typically handled by the web server they are served from, but we want
to start with as small a file as possible before that. 

A few of the optimizations these use are:

1. The prefix is a separate field, and only the unique idenifier part is specified
   in the `cells` list. This cuts all of the duplicate instances of the prefix from the file.
2. Instead of a complete GeoJSON geometry defintion, only the coordinates are used. This cuts 
   all of the duplicate instances of the type field from the file.
3. Coordinate precision is set to 2 decimal places, which means it varies by no more than 1km at the equator.
4. JSON is output in compact mode, with no line breaks, indentation, or spaces around the `:` and `,` characters.

### Landsat (WRS2)

- [Landsat Landsat WRS 2 Descending Path Row Shapefile | U.S. Geological Survey](https://www.usgs.gov/media/files/landsat-wrs-2-descending-path-row-shapefile)

These are defined as Polygons or MultiPolygons (across the antimeridian), and are all converted to MultiPolygons.

```bash
curl -O https://d9-wret.s3.us-west-2.amazonaws.com/assets/palladium/production/s3fs-public/atoms/files/WRS2_descending_0.zip
unzip WRS2_descending_0.zip
ogr2ogr -f GeoJSON -t_srs EPSG:4326 wrs2.geojson WRS2_descending.shp
python ./scripts/grid_maker.py WRS2 PR 2 1 wrs2.geojson > grid_maps/wrs2.json
```

### Sentinel-2 (MGRS)

- [Sentinel-2 scene boundaries](https://sentinels.copernicus.eu/documents/247904/1955685/S2A_OPER_GIP_TILPAR_MPC__20151209T095117_V20150622T000000_21000101T000000_B00.kml)

This are defined as a GeometryCollection of Polygon and Points, which this converts to MultiPolygons.
Antimeridan-spanning cells are handled with multiple Polygons.

```bash
curl -O https://sentinels.copernicus.eu/documents/247904/1955685/S2A_OPER_GIP_TILPAR_MPC__20151209T095117_V20150622T000000_21000101T000000_B00.kml
ogr2ogr -f GeoJSON -t_srs EPSG:4326 mgrs.geojson S2A_OPER_GIP_TILPAR_MPC__20151209T095117_V20150622T000000_21000101T000000_B00.kml
python scripts/grid_maker.py MGRS Name 3 0 mgrs.geojson > grid_maps/mgrs.json
```

### Copernicus DEM (CDEM)

- [COP-DEM](https://spacedata.copernicus.eu/documents/20123/122407/GEO1988-CopernicusDEM-RP-002_GridFile_I4.0_ESA.zip)

These are all Polygons and have no antimeridian-spanning cells.

```bash
curl -O https://spacedata.copernicus.eu/documents/20123/122407/GEO1988-CopernicusDEM-RP-002_GridFile_I4.0_ESA.zip
unzip GEO1988-CopernicusDEM-RP-002_GridFile_I4.0_ESA.zip
ogr2ogr -f GeoJSON -t_srs EPSG:4326 cdem.geojson GEO1988-CopernicusDEM-RP-002_GridFile_I4.0_ESA.shp/GEO1988-CopernicusDEM-RP-002_GridFile_I4.0_ESA.shp
python scripts/grid_maker.py CDEM GeoCellID 0 0 cdem.geojson > grid_maps/cdem.json
```

### NAIP (DOQQ)

- [NAIP: NAIP Quarter Quad and Seamline Shapefiles](https://www.fpacbc.usda.gov/geo/customer-service/naip-quarter-quad-shapefiles/index.html)

These are all Polygons and within CONUS (no antimeridian-spanning cells).

To process:

1. Download all 48 (AK and HI are excluded) from
  [NAIP: NAIP Quarter Quad and Seamline Shapefiles](https://www.fpacbc.usda.gov/geo/customer-service/naip-quarter-quad-shapefiles/index.html)
  and put them in the scripts directory.
2. run:

```bash
cd scripts
./naip_zip_to_geojson.sh
./naip_merge.py > grid_maps/doqq.json
```

In the Tennessee 2018 geometries, NW3408508 is set with a null geometry. However,
this grid cell overlaps with Georgia, so it's picked up from those definitions.

### TanDEM-X DEM (TDM)

The cells follow from the tile extents in the
[TanDEM-X DEM Products Specification Document](https://elib.dlr.de/223711/1/TD-GS-PS-0021_DEM-Product-Specification_v4.0.pdf),
so they are computed instead of downloaded.
These are all Polygons and have no antimeridian-spanning cells.

```bash
python scripts/tdm_grid.py > tdm.geojson
python scripts/grid_maker.py TDM code 0 0 tdm.geojson > grid_maps/tdm.json
```
