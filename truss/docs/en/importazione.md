# Importing .tsl files

Truss NX opens Truss2D desktop `.tsl` projects and converts them to its own model. The original file is not modified. Recognition is based on **content**, not the extension alone, because other programs use the same suffix.

## How to import

1. Save the current project if you want to keep it.
2. Choose **File → Open…** and select the `.tsl`.
3. Read the message giving the number of warnings and items not imported.
4. Open **Project** and scroll to the **Import report**.
5. Check every step, complete categories and roles, then recalculate.

An empty, truncated, oversized or unrecognised file is rejected and the project on screen remains unchanged. The report gives file name and date and stays with the project after saving to `.trussnx`.

## How to read the report

| Group | Meaning |
|---|---|
| **Information** | counts, normal conversions and choices to complete |
| **Warnings** | assumptions or corrections applied during conversion |
| **Data not imported** | file elements that do not enter the project |

Not every entry appears in every import: the report shows those relevant to the file.

![The import report of a .tsl file in the Project step](img/17-importazione-rapporto.jpg)

## The report entry by entry

### Counts and results

- **Counts**: number of nodes, members, supported nodes, load cases besides self-weight and combinations read.
- **Results ignored**: saved displacements and checks do not enter the project. They are recalculated by the Truss NX engine and are not treated as already validated results.
- **Updated design code**: checks are redone to NTC 2018 with EC3 and EC5, not the file's NTC 2008 rules.

### Self-weight and loads

- **Computed self-weight**: load case 1 becomes G1 action derived from members as A·L·γ, half per node. Nodal loads representing self-weight in the file are not reused.
- **Loads merged**: multiple records for the same node and load case become one row; Fx and Fy components are summed separately.
- **Load discarded**: a load with a direction other than x or y does not enter; the report identifies node and load case.

User load cases are initially imported as **Generic variable action**. Assign the correct category to each and, for timber, check duration.

### Supports and combinations

- **Support discarded**: a support with a direction other than x or y does not enter; the report identifies node and direction. Valid supports on the same node are merged into one Ux/Uy row.
- **Empty combination**: a combination without factors is kept and reported. Complete or delete it.
- **No combinations**: the file contains no combinations; generate or add them in the Combinations step.

Imported combinations initially have type **ULS**. Check factors and types before using results; it is often appropriate to assign categories and regenerate NTC 2018 combinations.

### Library materials

- **Timber moduli converted**: library elastic moduli are divided by 1000, from N/m² to kN/m².
- **Timber unit weight corrected**: unit weights that are ten times too large in the file are divided by 10. The entry states how many timbers are affected.
- **Steel shear modulus G corrected**: a G expressed in MPa in a kN/m² field is replaced with E/2.6.
- **Material from library**: if material E or γ in the model differs from the library entry, Truss NX uses the library values. The entry reports both pairs of values.

In Truss NX a material is a reference to the library: analysis and checks do not use two separate sources. After import, check that every material points to the intended entry and that optional E and γ overrides are intentional.

### Sections

- **Polygon discarded**: a section region declared neither solid nor hole is not imported. Check the indicated section and reconstruct the region if necessary.

Rectangular and circular sections keep their dimensions; other shapes arrive as generic polygonal sections. Check outlines, holes, area and properties calculated by the server.

### Roles and service class

- **Roles to assign**: top chord, bottom chord, vertical and diagonal are not inferred from the file. Role determines automatic steel buckling lengths; a missing role gives l₀ = L and a warning.
- **Default service class**: timber service class is set to 1. Check it in the Project step and, if needed, assign a different class to individual members.

## What to check after import

1. **Geometry**: coordinates, ends, coincident or isolated nodes, duplicate members and lengths.
2. **Roles**: assign them before relying on automatic buckling lengths.
3. **Library materials**: category, entry, E, γ and strengths; check the reported conversions.
4. **Sections**: dimensions, discarded polygons, properties and compression class.
5. **Service class**: project default and any member overrides.
6. **Restraints and buckling lengths**: set out-of-plane l₀ when there is no restraint at every node.
7. **Supports and loads**: check especially entries discarded for invalid direction.
8. **Categories and durations**: replace generic variable with the actual action and check default durations.
9. **Combinations**: correct empty ones, assign the right type or regenerate after classifying load cases.
10. **Analysis**: run a new analysis and assess results critically, without assuming that they match saved values.

## Why results may change

Truss NX corrects issues in the previous model and uses NTC 2018 with EC3 and EC5. In particular, centroidal properties, timber buckling rules, kmod, γM, buckling lengths and section classification change. A different and more severe result does not mean that import altered the file: read the report and [Validation and limits](validazione.md).

## File menu examples

**File → Examples** offers the timber English (Howe) truss, steel Warren truss and steel cantilever truss. They are presented as built-in projects and opened without an import report. Save them as `.trussnx` if you want to use them as a base.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/importazione.md).*
