# Formats

## Truss NX project (.trussnx)

This is the working format. It is a JSON file with `formato: "truss-progetto"` and `versione: 1`; it contains **inputs only**: general data, design office, options, nodes, members, supports, self-weight, load cases, combinations, factors, materials, libraries and import report when present. It contains no results or graphical state.

- **File → Save** overwrites the open file when the browser allows it; otherwise it asks where to save;
- **File → Save as…** creates a new `.trussnx`;
- **File → Open…** opens a `.trussnx` or a `.tsl`.

Recalculate after opening, free of charge. A future format version, invalid JSON or a project beyond the allowed limits is rejected. Editing through the app steps is recommended rather than changing the file by hand.

## .tsl files

Truss2D desktop `.tsl` files open with **File → Open…** and are converted with a report. Truss NX does not write `.tsl`: save work as `.trussnx`. See [Importing .tsl files](importazione.md).

## Word report (.docx)

From **Report and export**, with a complete and up-to-date analysis. The report contains:

- general data, codes and model with nodes, members, materials and sections;
- load cases, factors and combinations;
- axial force envelope, ULS reactions and maximum SLS displacements;
- check criteria and tables, with governing combination details;
- layout, envelope, deformed shape and utilisation figures;
- import report when present, declared limits and **Calculation code** block.

The block reports application, app version, engine version and validation references. The free **Preview** shows the same content without that block. The Word report costs **10 credits**, charged only once the document is produced.

## DXF drawing

Available views are:

| View | Content |
|---|---|
| **Layout** | truss with nodes, members, supports and loads |
| **Axial forces (envelope)** | N max and N min over the combinations |
| **Deformed shape** | deflected geometry of the selected case |
| **Checks** | maximum utilisation and member results |

Each file costs **10 credits per view**. Result views require an up-to-date analysis. The file carries the **ENGSOFT SRL — GeoStru** signature in a DXF group 999 comment: compliant readers ignore it and the geometry remains readable. An empty DXF or one not produced is not charged.

## GeoDropbox

With the **GeoDropbox** button, save the `.trussnx` project to a GeoDropbox project and reopen it from there, including on another computer. Saving and reopening use no credits.

## On-screen drawings

Layout, Axial forces, Deformed shape and Checks in the central column are free and require no export. The report preview is free too.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/formati.md).*
