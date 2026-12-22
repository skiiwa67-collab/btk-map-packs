# btk-map-packs

Public offline map pack releases and manifests for **BugOutToolKit**.

This repository hosts the offline freight, routing and road map packs that
BugOutToolKit downloads for trucker features. Packs are updated periodically and
published as [GitHub Releases](https://github.com/skiiwa67-collab/btk-map-packs/releases).
The repository itself only contains documentation and release metadata; the map
binaries are attached to each release.

## Hosting

GitHub Releases is the current primary host for these packs. A Cloudflare R2
mirror is planned for later.

Each release provides a `manifest.json` listing every file with its byte size,
SHA-256 checksum, license and source date, plus a `SHA256SUMS.txt`. Clients
should verify the SHA-256 of every downloaded file against the manifest.

## Asset naming

GitHub Releases does not allow `/` in asset names, so every asset uses a flat
name of the form:

```
<REGION>--<filename>
```

For example, `TX--poi-open.sqlite` is the Texas `poi-open.sqlite` file. The
`path` field in `manifest.json` gives the file's location inside an installed
pack, and the `file` field gives the flat asset name to download:

```
<base_url><file>
```

## Current active release: `tx-2026-12` (Texas, December 2026)

Release page: https://github.com/skiiwa67-collab/btk-map-packs/releases/tag/tx-2026-12
Manifest: [`releases/tx-2026-12/manifest.json`](releases/tx-2026-12/manifest.json)

Sources:

- OpenStreetMap extract: Geofabrik `texas-261221.osm.pbf` (OSM data as of 2026-12-21 21:22 UTC)
- Road basemaps: Protomaps daily build `20261222`, Basemap `4.15.2` (OSM data as of 2026-12-22 04:00 UTC)

| Asset | Size (bytes) | Description | License |
|---|---:|---|---|
| `TX--base-poi-odbl.sqlite` | 102,400 | Base rest-stop POIs (SQLite) | ODbL-1.0 |
| `TX--base-poi-odbl.pmtiles` | 299,752 | Base rest-stop POIs (PMTiles) | ODbL-1.0 |
| `TX--poi-odbl.sqlite` | 724,992 | OSM freight POIs: truck stops, weigh stations, rest areas, EV chargers (SQLite) | ODbL-1.0 |
| `TX--freight-odbl.pmtiles` | 69,992,353 | OSM freight POIs and truck restrictions incl. height limits (PMTiles) | ODbL-1.0 |
| `TX--poi-open.sqlite` | 1,753,088 | Public-domain truck parking, rest areas, WIM stations, bridge clearances (SQLite) | US Public Domain / TxDOT Open Data |
| `TX--freight-open.pmtiles` | 2,840,283 | Public-domain truck parking, rest areas, WIM stations, bridge clearances (PMTiles) | US Public Domain / TxDOT Open Data |
| `TX--tiles.tar` | 1,680,261,120 | Valhalla 3.9.1 routing graph (truck and auto) | ODbL-1.0 |
| `TX--tx-z14.pmtiles` | 664,694,334 | Texas road basemap, zoom 0-14 | ODbL-1.0 + Natural Earth (public domain) |
| `TX--dfw-z14.pmtiles` | 75,432,745 | Dallas-Fort Worth road basemap, zoom 0-14 | ODbL-1.0 + Natural Earth (public domain) |
| `TX--dfw-base-z10.pmtiles` | 2,434,516 | Dallas-Fort Worth starter basemap, zoom 0-10 | ODbL-1.0 + Natural Earth (public domain) |
| `manifest.json` | see release | Manifest for this release | metadata |
| `SHA256SUMS.txt` | see release | SHA-256 checksums of the assets above and `manifest.json` | metadata |

Every downloadable entry in `manifest.json` (`files`, `freightpack_compat_files` and
`regional_assets`) is a live downloadable asset on this release: the 10 assets in the
table above.

The 16 raw CSV/NDJSON source extracts used to build the pack are recorded only as
metadata in the top-level `source_extracts` array. They are not attached to this
release and cannot be downloaded.

## Licenses and attribution

OpenStreetMap-derived files and public-domain government files are kept strictly
separate (separate files, separate SQLite databases, separate PMTiles archives).

**OpenStreetMap (ODbL-1.0)** - `*-odbl.*`, `TX--tiles.tar`, and the road basemaps:

> Map data © OpenStreetMap contributors, licensed under the Open Database
> License 1.0 (ODbL 1.0): https://www.openstreetmap.org/copyright

The road basemaps are Protomaps Basemap builds and also include Natural Earth
data (public domain). The routing graph is derived from OpenStreetMap data and
built with Valhalla (MIT).

**Public domain / U.S. and Texas government sources** - `*-open.*`:

- Truck parking: USDOT Bureau of Transportation Statistics (BTS) / FHWA National Transportation Atlas Database (NTAD) Truck Stop Parking (public domain)
- Weigh-in-motion stations: USDOT BTS / FHWA NTAD Weigh-in-Motion Stations (public domain)
- Bridge clearances: FHWA National Bridge Inventory (NBI) via USDOT BTS NTAD (public domain). FHWA: not for route clearance; obey posted signs.
- Texas safety rest areas: Texas Department of Transportation (TxDOT) GIS Open Data (public domain / state open data)

See [ATTRIBUTION.md](ATTRIBUTION.md) and [LICENSES.json](LICENSES.json) for details.

Map data is provided for convenience only. Always obey posted road signs and
restrictions.
