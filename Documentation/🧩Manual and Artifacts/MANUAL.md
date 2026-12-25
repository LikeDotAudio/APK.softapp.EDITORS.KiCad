# KiCad Netlist Generator — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to edit schematic components, their pins and their nets. The app writes them as a KiCad Eeschema netlist. It can also save an IFC model of the circuit.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **KiCad Netlist Generator**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![KiCad Netlist Generator](../%F0%9F%93%B8Shots/kicad.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The three components are the sample that a new block starts with.*

| Area | Contents |
|---|---|
| Top bar | Open, Save Model, Discovered, Download .net, Save & Return, close |
| Second bar | Schematic and Netlist tabs, Add Component, counts of components and nets |
| Stage | One block for each component, with pin names on the left and net names on the right |
| Right panel | The inspector for the selected component |

## Operate the app

### Edit a circuit

1. Select **Add Component**.
2. Select the component block.
3. Type the reference, value, footprint and description.
4. Type the BIM part as `maker/model` if you know it.
5. Edit each pin number, pin name and net in the pin table.
6. To delete the component, select **Delete**.

### Write a netlist

1. Select **KiCad S-Expr Netlist** to read the text.
2. Select **Download .net**.

### Save and open

1. Select **Save Model** to write the `.json` file and the `.ifc` file.
2. Select **Open** to read one of these files.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |
| A `.net` file does not open | The netlist is an output only | Open the `.json` or `.ifc` file. |
| The Discovered table is empty or says there is no bus | No broker is reachable, or the page has no `/FrontEnd/shared/apk-bus.js` | Open the app through the APK.audio portal. Editing and saving still work. |
| A component type is `USERDEFINED` in the IFC file | The BIM API did not give the part, or no part is named | Type the part id, then save again. |

## Limits

- The app does not read a KiCad schematic or a `.net` file.
- The app does not do an electrical rules check.
- The netlist gives `http://APK.audio` as the datasheet of each component.
