# Contracts — EDITORS.KiCad

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## HTTP

| Request | Use | Kept by |
|---|---|---|
| `GET <BIM API>/parts/<maker>/<model>.ifc` | type of each component that names a BIM part | [`js/netlistIfc.js:173`](../../js/netlistIfc.js#L173) |
| `window.APK_BIM_API` | overrides the default `/api/bim` | [`js/netlistIfc.js:170`](../../js/netlistIfc.js#L170) |


## Block and file format

The block is `{type: "kicad", id, projectName, components: [{ref, value, footprint, description, bimId?, pins: [{number, name, net}]}]}` ([`js/kicadModel.js:151`](../../js/kicadModel.js#L151)). Download writes a KiCad netlist, `(export (version "E") …)` ([`js/kicadModel.js:135`](../../js/kicadModel.js#L135)). Save Model writes `apk.kicad/1` JSON and an IFC4X3_ADD2 twin ([`js/netlistIfc.js:42`](../../js/netlistIfc.js#L42)).

## Exports

`netlistFromModel`, `modelFromNetlist`, `netlistToIfc`, `ifcToNetlist` and `fetchPartTypes` in [`js/netlistIfc.js:240`](../../js/netlistIfc.js#L240). `linkBlock` and `mountDiscovered` in [`js/softappLink.js:20`](../../js/softappLink.js#L20). `renderKiCadSchematicSvg` in [`js/kicadSvg.js:9`](../../js/kicadSvg.js#L9).

## Config and tools

`config/discovered.json` key `kinds`: the kinds of discovered thing to list ([`js/softappLink.js:75`](../../js/softappLink.js#L75)). `scripts/validate-ifc.py FILE.ifc ...` checks an exported netlist and exits 1 on a problem ([`scripts/validate-ifc.py:19`](../../scripts/validate-ifc.py#L19)).

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `kicad`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Message bus (read only unless a section above says otherwise)

| Item | Contract | Kept by |
|---|---|---|
| discovery feed | subscribes `Topics.protocols.wildcard()`, `Topics.bareMetal.wildcard()`, then each protocol's discovery and `/verified` wildcards | [`vendor/apk-softapp/apk-softapp.js:698`](../../vendor/apk-softapp/apk-softapp.js#L698) |
| identity | MAC, else serial, else agent name; never an IP address | [`vendor/apk-softapp/apk-softapp.js:79`](../../vendor/apk-softapp/apk-softapp.js#L79) |
| trust | verified within 5 minutes is `good`, older is `kinda`, lost or offline is `dead` | [`vendor/apk-softapp/apk-softapp.js:178`](../../vendor/apk-softapp/apk-softapp.js#L178) |

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/app.js:214`](../../js/app.js#L214)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| KiCad netlist, version "E" | Download .net |
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |

## Other exports and formats

| Item | Contract | Kept by |
|---|---|---|
| netlist object | `{id, name, blockType: "kicad"\|"kicad_netlist", components: [{ref, value, footprint, description, lib, part, bimId, listed, pins: [{number, name, type}]}], nets: [{name, code, nodes: [{ref, pin}]}]}` | [`js/netlistIfc.js:33`](../../js/netlistIfc.js#L33) |
| `netlistFromBlock`, `blockFromNetlist` | the DATATYPE.KiCad block shape `{type: "kicad_netlist", components, nets}` | [`js/netlistIfc.js:107`](../../js/netlistIfc.js#L107) [`js/netlistIfc.js:137`](../../js/netlistIfc.js#L137) |
| `flowOf`, `netSystemOf` | KiCad pin type to IFC flow direction; net name to EARTHING, ELECTRICAL or SIGNAL | [`js/netlistIfc.js:152`](../../js/netlistIfc.js#L152) [`js/netlistIfc.js:161`](../../js/netlistIfc.js#L161) |
| `partTypeEntity`, `partIfcUrl`, `bimApi` | BIM part type lookup | [`js/netlistIfc.js:200`](../../js/netlistIfc.js#L200) [`js/netlistIfc.js:173`](../../js/netlistIfc.js#L173) |
| IFC property sets | `APK_KiCadNetlist` (Schema, NetlistId, BlockType), `APK_KiCadComponent` (Value, Footprint, Library, Symbol, BimPart, Listed), `APK_KiCadPin` (ElectricalType), `APK_KiCadNet` (Code) | [`js/netlistIfc.js:11`](../../js/netlistIfc.js#L11) |
| part request | `Accept: model/step, application/x-step`; the text must start `ISO-10303-21` | [`js/netlistIfc.js:188`](../../js/netlistIfc.js#L188) |
| block defaults | `id` `kicad_<time>`, `projectName`; each component `{ref, value, footprint, description, bimId?, pins}` | [`js/kicadModel.js:8`](../../js/kicadModel.js#L8) |
| discovered row | `{id, name, mac, serial, vendor, protocols, ips, state, why}` | [`js/softappLink.js:43`](../../js/softappLink.js#L43) |
| tables | APKTable ids `kicad-pins`, `kicad-discovered` | [`js/app.js:130`](../../js/app.js#L130) |
| `vendor-ifc.mjs [--check]` | builds `vendor/apk-contracts/apk-ifc.js` from `contracts/src/ifc`; `--check` exits 1 when stale | [`scripts/vendor-ifc.mjs:47`](../../scripts/vendor-ifc.mjs#L47) |
| `validate-ifc.py` output | one JSON object per file: `file, schema, statements, first, pset_problems, connection_problems, ids, ids_failed, nets, checks, oracle` | [`scripts/validate-ifc.py:96`](../../scripts/validate-ifc.py#L96) |

## Audit coverage

Line-by-line audit of the source. Files under `vendor/` and `Documentation/` are not included.

Read: display.json, package.json, config/discovered.json, index.html, js/*.js, scripts/*.

Not read: README.md, css/theme.css, test/*.mjs, test/fixtures/*.

Rows above that concern the files that were not read were not re-checked.
