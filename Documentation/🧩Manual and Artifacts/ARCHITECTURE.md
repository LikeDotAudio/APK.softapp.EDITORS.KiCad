# Architecture — EDITORS.KiCad

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/app.js` | the screen: tabs, inspector, pin table, buttons |
| `js/kicadModel.js` | components, pins, net map, netlist text |
| `js/kicadSvg.js` | the schematic drawing |
| `js/netlistIfc.js` | netlist to IFC and back |
| `js/softappLink.js` | CAD bridge and Discovered table |
| `scripts/` | IFC codec vendoring and the test-time oracle |

## Flow

A CAD `load` or an opened file makes a `KiCadModel`. Each edit posts `blockChanged`. Save posts `blockSave`, or downloads when no CAD is present.

## Tests

`npm test` runs node's test runner. The tests are in `test/`: model, IFC round trip and the CAD bridge.
