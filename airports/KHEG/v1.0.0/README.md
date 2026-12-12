# KHEG (Herlong Recreational Airport, Jacksonville FL) airport layout database, as used in the GARAGEDUCKY KHEG EP.01 video

Status: RELEASE CANDIDATE (R3), prepared 2026-12-11 for the channel owner's approval. Not yet published.
NOT FOR NAVIGATION. Educational reconstruction. Every feature carries a status (VERIFIED, HIGH_CONFIDENCE_INFERRED or
UNKNOWN) and its sources; notes give the digitising tolerance where one was estimated.

## Licence and what it covers
| Part | Terms |
|---|---|
| The KHEG derivative database (geometry/, data/, docs/, sources/, DATABASE_INVENTORY.json, REDACTIONS.json) | Open Database License (ODbL) v1.0: https://opendatacommons.org/licenses/odbl/1-0/. Full text in odbl-10.txt (official plain-text version, unmodified). It contains information from OpenStreetMap, © OpenStreetMap contributors (https://www.openstreetmap.org/copyright). |
| FAA material (NASR, Chart Supplement, d-TPP) and USDA FSA NAIP measurements | keep their existing public status (U.S. Government works; NAIP public domain per USGS EROS). The ODbL covers the database, not other rights in its individual contents (ODbL 2.4). |
| Other third-party material (Jacksonville Aviation Authority designations and figures; the ODbL text itself; anything else in the source register) | each source's own terms. The JAA document is not included. |
| GARAGEDUCKY videos, name, logo, character, intro/outro, voices and audio, production code and tools | not part of this data release and not licensed by it |

LICENSE.txt gives the same in full; ATTRIBUTION.txt gives the credit.

## Why this exists
The KHEG EP.01 video (GARAGEDUCKY) shows maps drawn from this database. ODbL section 4.6 asks anyone who publicly uses
a Produced Work made from a Derivative Database to offer that Derivative Database (or the alterations) free of charge
in machine-readable form. This package offers the entire Derivative Database, the OpenStreetMap input it was made from,
and per-feature notes on every change.

## Files
| File | What it is |
|---|---|
| geometry/KHEG_GEOMETRY_LOCAL_M.json | the 62 airport features in local metres; `projection` gives the PROJ string (transverse Mercator about the FAA airport reference point, x east, y north). The video's map renderer read this file. |
| geometry/KHEG_GEOMETRY.geojson | the same 62 features in WGS84 lon/lat (GeoJSON), each with `status`, `sources` and notes |
| data/KHEG_MEASUREMENTS_PUBLIC.json | runway, taxiway, apron, run-up and holding-position measurements (FAA NASR values, USDA NAIP imagery checks, OSM element ids). The renderer read `runways` and `holding_positions`. |
| data/KHEG_AIRPORT_DATA_PUBLIC.json | the airport summary built from the same data: runways, runway relation, taxiways, ramps, run-up pads, holding positions, closed pavements, frequencies, remarks, accuracy classes, known limitations |
| data/KHEG_V6_SCENARIO_ROUTES.json | the illustrative aircraft routes and story times drawn in the video (an example, not a procedure). Its "local TM" is the `projection` above. |
| data/FEATURE_PROVENANCE.csv | one row per feature: status, sources, OpenStreetMap element ids, how the feature was made or changed |
| data/KHEG_SOURCE_REGISTER.json | every source with publisher, URL, date, SHA-256 of the copy used, terms as recorded, purpose. Its `local_file` entries name the producer's copies; the OpenStreetMap extract, the NASR extract and the NAIP request metadata are in sources/, the rest are not redistributed (DATABASE_INVENTORY.json says why). |
| docs/KHEG_MAP_VERIFICATION_PUBLIC.md | the producer's verification notes for the V6 map (Korean) |
| sources/OSM_overpass_KHEG_20261208.json | the OpenStreetMap input (Overpass API extract, osm_base 2026-12-09T04:34:23Z; no contributor metadata) |
| sources/NASR_2026-11-26_HEG_extract.json | the FAA NASR rows for HEG (airport, runways, runway ends, remarks, attendance) used for runways and the reference point |
| sources/naip/*.json | USGS The National Map NAIP service description, footprint query and the request URL/bbox of each image crop that was measured or digitised |
| DATABASE_INVENTORY.json | every file of the producer's airport folder and every data file of the V6 production, with included / excluded and why |
| REDACTIONS.json | the 19 values that quoted the airport operator's master plan: where they were, SHA-256 of the removed text, and the facts they stated, now in our own words in a `<key>_facts` field |
| LICENSE.txt, odbl-10.txt, ATTRIBUTION.txt | licence and credit |
| SHA256SUMS.txt | SHA-256 of every other file in this package |

## How the database was made (what was done to the OpenStreetMap data)
* Runways, thresholds and the airport reference point: FAA NASR (not OpenStreetMap); runway outlines checked against
  FAA Chart Supplement and USDA NAIP imagery (2023-01-27).
* Taxiway centrelines: OpenStreetMap ways, checked against NAIP 0.3 m imagery. Taxiway A west end: OpenStreetMap
  vertices 0-3 were replaced by the painted centreline digitised on NAIP (OpenStreetMap was up to 7.5 m off).
* Taxiway pavement: the OpenStreetMap centreline buffered by the median width measured on NAIP.
* Run-up pads: OpenStreetMap outlines; the 1-4.6 m gap between each outline and the taxiway pavement was closed
  because NAIP shows continuous pavement.
* Aprons, buildings, windcone, aerodrome outline: OpenStreetMap geometry. One OpenStreetMap stub (TAXILANE_S) is kept
  and marked not drawn.
* Holding-position markings, the Taxiway A flare onto Runway 07 and the closed-runway outlines: digitised from NAIP
  imagery (not in OpenStreetMap). The ultralight-area label position follows the FAA Chart Supplement sketch.
* Taxiway letters A-E, the ramp names and a few figures (lengths, areas, separations): the airport operator's
  designations and figures (Jacksonville Aviation Authority, Herlong Master Plan 2007, cited per feature). No text,
  figure or page of that document is included; where the producer's files quoted it, the quotation was replaced by
  the facts in our own words (REDACTIONS.json).
FEATURE_PROVENANCE.csv gives this per feature, and the OpenStreetMap input is in sources/ so every change can be checked.

## Other sources and their terms
* FAA NASR, Chart Supplement, d-TPP: U.S. Government works (17 U.S.C. 105), public domain.
* USDA FSA NAIP imagery, served by USGS The National Map ("USGS, USDA, The National Map: Orthoimagery"): public domain
  (USGS EROS NAIP page). The imagery is not included, only positions measured from it and the request metadata.
* Jacksonville Aviation Authority master plan: designations and figures only (see above). The document is not
  redistributed; no reuse terms were found for it.

## Version
Database snapshot used for KHEG V6 (OpenStreetMap base 2026-12-09). Release candidate R3, 2026-12-11 (R2 + licence scope in LICENSE.txt and README.md; data files unchanged). Publisher: GARAGEDUCKY.
