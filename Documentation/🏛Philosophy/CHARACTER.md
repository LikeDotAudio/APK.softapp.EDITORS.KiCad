# Character — EDITORS.KiCad

← [Wiki home](../README.md)

This editor treats a schematic as data first. A small drawing sits on top of an exact model that two other formats can carry.

## What it cares about

- One write path for each format, with the same model behind both.
- Escaped output: every model text is escaped before it goes into SVG or S-expression.
- No vendored LGPL code in the page.

## Its voice

- "Every text from the model is escaped before it goes into the SVG markup." ([`js/kicadSvg.js:5`](../../js/kicadSvg.js#L5))
- "never '*', a .json download only when there is no CAD around the page." ([`js/softappLink.js:7`](../../js/softappLink.js#L7))
- """"The IfcOpenShell check of an exported KiCad netlist (js/netlistIfc.js). Test-time only: IfcOpenShell is" ([`scripts/validate-ifc.py:3`](../../scripts/validate-ifc.py#L3))
- "The netlist → EDITORS.KiCad's block ({type: 'kicad', id, projectName, components}); each pin's net is the one it is in." ([`js/netlistIfc.js:80`](../../js/netlistIfc.js#L80))

## Odd choices and scars

- The vocabulary of the netlist block is shared with a second page, `DATATYPE.KiCad`, so two converters live side by side ([`js/netlistIfc.js:107`](../../js/netlistIfc.js#L107)).
- A net is a circuit in IFC, never a chain of port pairs ([`scripts/validate-ifc.py:18`](../../scripts/validate-ifc.py#L18)).
- A repeated reference gets a `#2` key so that two `U1` parts keep separate identities ([`js/netlistIfc.js:224`](../../js/netlistIfc.js#L224)).
