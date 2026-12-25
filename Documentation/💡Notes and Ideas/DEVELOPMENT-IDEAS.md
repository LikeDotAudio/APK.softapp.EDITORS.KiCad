# Development ideas — EDITORS.KiCad

← [Wiki home](../README.md)

Design directions that the code, comments and history show. This page is not a plan. Roadmap items live only in the root `roadmap.htm`.

## One netlist, two blocks

The same converter serves this editor and the data type `kicad_netlist` (ROAD-3583). The reason: the IFC file must be the same whichever page wrote it.

## The BIM part as the type

A component that names a part becomes an occurrence of that IFC type. The direction is to make the library the source of electrical facts, not typed text.
