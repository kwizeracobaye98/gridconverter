# Rwanda Grid Converter

Single-page map and coordinate conversion tool for Rwanda multi-sheet grid work.

## What It Does

- Converts `6-digit grid references` to `WGS84 geographic coordinates`
- Converts `WGS84 coordinates` back to `6-digit grid references`
- Shows results on an interactive `Leaflet` map
- Lets you `locate` your live position on the map
- Allows pinning places, naming them, building simple routes, and generating reports

## Supported Sheets

- `GAKO`
- `GABIRO`
- `MIHINDI`
- `NYAGATARE`

`GAKO` uses its original GPS-calibrated base constants.

`GABIRO`, `MIHINDI`, and `NYAGATARE` use the newer sheet ranges and reference points currently configured in `index.html`.

## Main File

- `index.html`: complete app UI, map logic, conversion logic, and sheet configuration
- `image.png`: logo used on the login screen

## Features

- `Grid -> Geo` conversion
- `Geo -> Grid` conversion
- Sheet switching between all 4 loaded maps
- Map layers: street, satellite, and topo
- `Locate me` button that places your location icon on the map and centers the view on you
- Pin history with edit and delete actions
- Route creation between selected pins
- Report generation for saved pins and routes

## How To Use

1. Open `index.html` in a browser.
2. Unlock the app from the login screen.
3. Choose the sheet you want to work with.
4. Use either:
   - `Grid -> Geo` to convert a 6-digit grid reference
   - `Geo -> Grid` to convert decimal or DMS coordinates
5. Use `Show on Map` to place the result on the map.
6. Click `Locate me` if you want the map to jump to your current position.
7. Click on the map to add and name pinned locations.

## Notes

- The app uses browser geolocation, so `Locate me` depends on location permission being allowed.
- Sheet calibration and reference data are stored directly inside `index.html`.
- If you need to change map ranges, anchors, or grid constants, edit the `SHEETS` configuration in `index.html`.

## Project Status

This is a lightweight browser-based tool with no build step and no package installation required.
