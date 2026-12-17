# Truss NX

**Truss NX** is the GeoStru app for the analysis of **steel and timber roof trusses and plane trusses**. It is the web port of the Truss2D desktop application: the model consists of pin-jointed members carrying axial force only.

The drawing in the centre shows the truss as you build it. After the analysis it displays axial forces, the deformed shape and check results; the **Checks** panel on the right provides a summary.

[**Open Truss NX**](https://nx.geostru.ai/truss/){ .md-button .md-button--primary }

![Truss NX: the ten steps, the axial-force drawing and the checks panel](img/11-panoramica.jpg)

## Who it is for

It is for the structural designer who needs to model and check a plane truss, from roof trusses to Warren girders and cantilever trusses. You can start from the **New project**, an example in the **File** menu, a generated geometry, free modelling or a `.tsl` file.

## What it does

- generates eight types: **Standard (Howe), Fink, English, Fan, Warren, Neville, Cantilever and German (raised tie)**;
- supports free modelling of nodes and members, with top chord, bottom chord, vertical and diagonal roles;
- handles pins and rollers, nodal load cases and member self-weight;
- generates **ULS and SLS** combinations to NTC 2018, with editable factors;
- performs linear truss analysis and calculates displacements, axial forces, reactions and envelopes;
- checks members in tension, compression and buckling to **NTC 2018 with EC3 and EC5**;
- calculates centroidal section properties on the server;
- imports `.tsl` files with a report of conversions and data not imported;
- produces a traceable Word report and DXF drawings of four views;
- saves to `.trussnx` and GeoDropbox.

Assumptions and formulas are in [Theory](teoria.md).

## What it does not do

These limits are part of the model, not secondary warnings.

- **No member bending, shear or moment.** Loads must act at the nodes. Self-weight is lumped at the nodes and causes no local bending.
- **No global second-order effects.** The analysis is linear and first order; buckling is checked member by member.
- **No connection checks.** Nodes, bolts, welds, timber connections, eccentricities and gusset plates must be checked separately.
- **No class 4 effective area.** A class 4 steel member in compression is **not checkable**.
- **No automatic deflection checks.** SLS displacements are calculated and reported, but not compared with a limit.
- **No torsional, flexural-torsional or lateral-torsional buckling**, and no N-M interaction.
- **No section rotation per member.** The vertical section axis lies in the truss plane.
- **No hollow timber sections**, or timber checks for bending, shear, compression perpendicular to grain, fire or deferred deformation.
- **No steel cables or tension rods**, elastic supports, imposed settlements, or seismic, EQU and GEO combinations.
- **No very large models.** The dense solver is intended for trusses of the size usual in desktop applications.

The choice of scheme, restraints, actions and connections remains the designer's responsibility.

## The ten steps

| Step | What it contains |
|---|---|
| 1. Project | general data, design code, service class, location, design office and import report |
| 2. Geometry | eight-type generator, nodes, members and roles |
| 3. Materials and sections | catalogue, libraries, assignments, buckling lengths and verification options |
| 4. Supports | restrained Ux and Uy directions, pins and rollers |
| 5. Loads | self-weight, load cases, categories, durations and nodal forces |
| 6. Combinations | γ and ψ factors, NTC 2018 generation and editable matrix |
| 7. Analysis | data validation, analysis and member checks |
| 8. Results | load cases, combinations, envelope, forces, displacements and reactions |
| 9. Checks | utilisation, results, governing combinations and intermediate values |
| 10. Report and export | preview, Word report and DXF drawings |

Every step is described in the [Workflow](workflow.md).

## Free and with credits

Modelling, the generator, **analysis**, checks, on-screen drawings and the **report preview** use no credits. The Word report costs **10 credits**, each DXF view costs **10 credits**, and every assistant message costs **3 credits**. A failed operation is not charged. See [Credits](crediti.md).

## Session and saving

The project stays in the session for **30 minutes of inactivity**. Save it with **File → Save** or **Save as…** to a `.trussnx` file, or to **GeoDropbox**.

!!! warning "Note"
    Changes are saved automatically in the session: «Changes saved», bottom left, does not mean saved to a file on your computer. The **Save** button in the top bar writes the file.

## Manual map

| Chapter | Content |
|---|---|
| [Quick start](quickstart.md) | from New project to the report; a generated Warren truss |
| [Workflow](workflow.md) | the ten steps, central drawing and Checks panel |
| [Theory](teoria.md) | truss bars, combinations, sections, steel, timber and buckling |
| [Importing .tsl files](importazione.md) | opening, entry-by-entry report and follow-up checks |
| [Formats](formati.md) | `.trussnx`, `.tsl`, Word, DXF and GeoDropbox |
| [Credits](crediti.md) | free actions, rates, repeated output and errors |
| [AI assistant](assistente.md) | reading, editing, analysis and assistant limits |
| [Validation and limits](validazione.md) | tests, references, deviations and scope |
| [Frequently asked questions](faq.md) | mechanisms, class 4, restraints, combinations and other common questions |

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/index.md).*
