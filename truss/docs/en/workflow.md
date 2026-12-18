# Workflow

Truss NX has ten steps, listed on the left. Every step saves data in the session and reports **Completed**, **To complete**, **Ready**, **Calculated** or **To be corrected**. The drawing updates in the centre; the **Checks** panel on the right summarises the results.

Model units are **m, kN, kN/m² and kN/m³**. The x axis points right and y upwards. N is positive in tension. Generic section vertices are entered in cm, as stated in the field.

## 1. Project

![The Project step](img/01-progetto.jpg)

### General data and design office

Enter **Name of the work**, **Description**, **Client**, **Site**, **Designer** and **Date**. The **Design office** section contains heading, address, contacts and VAT number for the report.

### Design code and service class

The code is **NTC 2018 — steel to EN 1993-1-1 (EC3), timber to EN 1995-1-1 (EC5)**. Choose the **Timber service class (project default)**:

- class 1: heated indoor spaces;
- class 2: covered unheated spaces;
- class 3: exposed to the weather.

Together with action duration, the class determines kmod. In Materials and sections you can assign a different class to an individual member.

### Site location

Search for a place with **Search**, click the map or drag the marker. **Latitude** and **Longitude** are updated; **Altitude [m]** can be entered by hand. The location documents the project: it does not automatically generate snow or wind loads.

### Import report

If the project comes from a `.tsl`, the **Import report** is at the bottom. See [Importing .tsl files](importazione.md).

## 2. Geometry

![The Geometry step with the truss type generator](img/02-geometria.jpg)

### Generate from a type

Choose one of the eight **Truss types**, complete the **Geometric parameters** and select **Initial materials and sections** for chords and web members. The server **Preview** updates and shows node, member and reaction counts.

**Replace geometry** applies the result. If a geometry already exists, confirmation lists the nodes, members, supports and nodal loads that will be lost. Load cases, combinations, materials, libraries and options are kept. Impossible parameters, coincident nodes or an unstable type block the operation without changing the project.

![Generator preview with the counts of nodes, members and reactions](img/13-generatore-warren.jpg)

### Nodes and members

With **Add node**, define **Id**, X and Y in metres. With **Add member**, define **Id**, **Node 1**, **Node 2** and **Role**. The role drives automatic buckling lengths.

The server reports duplicate identifiers, coincident or isolated nodes, duplicate members, identical ends, zero length and references to missing nodes. Deleting a node does not delete connected members: they must be corrected.

The summary shows n, m, r and 2n − (m + r). The count is an indicator, not proof of stability. The **Layout** drawing shows node and member numbers, roles, supports and span; click an element to open its row and the inspector panel (see [Editing from the drawing](#editing-from-the-drawing)).

## 3. Materials and sections

![The Materials and sections step](img/03-materiali.jpg)

### Project materials

**Add from catalogue** copies NTC 2018 steels, EN 338 and EN 14080 timbers, or rolled profiles into the library. A project material points to a library entry: E and γ derive from it. **Optional overrides** change E and γ only; strengths remain those of the library entry.

### Project sections

Available shapes are I/H, angle, double angle, circular, rectangular and square hollow sections, solid rectangles and circles, and generic polygonal sections. The server calculates outline, centroid, area, inertias, radii of gyration, class and relevant curves.

For a generic section, add non-overlapping **Solid regions** and **Void regions (holes)**. Enter one vertex per line as `x ; y`, in cm. The vertical section axis lies in the truss plane.

![The NX section catalogue, filtered by name](img/16-catalogo-profili.jpg)

### Member assignments

**Assign by group** applies material and section to all members or to one role. The table then allows member-by-member control:

- **Service class**, if different from the project default;
- **In-plane l₀** and **Out-of-plane l₀**, in metres;
- **Area reduction for holes** for steel tension.

A blank l₀ activates the automatic rule. For timber, the default is L in both planes; out of plane this means a restraint at every node unless you set another length.

### Verification options

- **Timber from controlled production** selects column B of γM;
- **Appendix BB reductions · EC3** enables EC3 buckling lengths;
- **Hollow sections welded around the full perimeter** enables l₀ = 0.75 L for relevant web members.

BB reductions require chords to restrain web member ends and connections to have at least two bolts or a weld. The designer must confirm these conditions.

## 4. Supports

![The Supports step](img/04-vincoli.jpg)

Choose **Add restraint**, then the node and **Restrained directions**:

- **Pin (Ux + Uy)** restrains both translations;
- **Roller (Uy only)** restrains vertical translation;
- **Horizontal roller (Ux only)** restrains horizontal translation.

The server reports supports on missing nodes, duplicate rows and rows that restrain no direction. The **Restraint summary** shows r and 2n − (m + r), but only the engine establishes whether the truss is a mechanism during analysis. Pins and rollers appear on the nodes in **Layout**.

## 5. Loads

![The Loads step with the load cases](img/05-carichi.jpg)

### Member self-weight

**Include member self-weight** enables structural permanent action G1 with Id 1. The server calculates A·L·γ for each member and assigns half to each end node. It is not an editable load case like the others.

### Load cases

Choose **Add load case** and assign **Name**, **Action category** and optionally **Load duration**. Categories are G1, G2, roof maintenance, snow up to or above 1000 m, wind and generic variable. The default duration derives from the category and is used for timber kmod.

With **Add load**, enter node, Fx and Fy in kN. A gravity load has **negative Fy**. The engine works with nodal loads: roof pressures are converted by the **Roof loads** panel below, and from the drawing you can load several nodes at once (see [Editing from the drawing](#editing-from-the-drawing)).

The server checks reserved or duplicate Ids, duplicate names, missing nodes and zero loads. In **Layout**, forces are grouped by node and load case.

### Roof loads

![Roof loads generated from kN/m²](img/20-copertura.jpg)

Instead of typing loads node by node you can give them per unit area and let the program distribute them.

- **Truss spacing** in m and **loaded members**: by default those with the *Top chord* role, or a list of Ids.
- **G2 roofing** in kN/m² measured on the sloping surface (covering, battens, insulation…).
- **Snow** to NTC 2018 §3.4: zone, site altitude, C_E and C_t; μ₁ is computed from the slope of each pitch and q_s acts on the horizontal projection. Alternatively type q_s directly (required above 1500 m). On a duo-pitch roof the program creates the three alternative cases i, ii and iii, with half snow on one pitch.
- **Wind** as a pressure normal to the windward and leeward pitch, in kN/m² (positive towards the roof, negative for suction), in both directions.

**Generate loads** creates load cases marked *generated*: each purlin carries half of the load to each of the member's two nodes. The summary shows q_sk, μ₁ and q_s per pitch and the resultants of each load case. The generated combinations update by themselves: snow and wind enter the analysis at once, and load cases of the same kind (the three snow cases, the two wind directions) are never added together. Generating again rewrites the generated load cases, hand edits included; the load cases you created stay, so remove those the roof loads replace or you would count them twice. The parameters are saved in the project and the report lists them.

## 6. Combinations

![The Combinations step with the factors](img/06-combinazioni.jpg)

In **Combination factors**, check γ for unfavourable and favourable actions and ψ0, ψ1, ψ2 by category. **Restore NTC 2018 values** restores the defaults. Values are stored in the project and printed in the report.

**Generate combinations** produces ULS, SLS rare, frequent and quasi-permanent combinations. Each variable action leads in turn; load cases in the same category are alternatives; maintenance is not combined with snow and wind. Generated combinations that have not been edited are replaced; manual or edited combinations remain at the end and duplicates are removed.

In the **Combination matrix**, an empty cell means 0. You can change name, type and factors, or use **Add manual combination**. A combination referring to a deleted or missing load case stops the analysis. Without ULS combinations there are no member checks.

![The matrix of the combinations generated to NTC 2018](img/14-combinazioni-matrice.jpg)

## 7. Analysis

![The Analysis step after a successful run](img/07-calcolo.jpg)

The top card summarises the model (nodes, members, supported nodes with the restrained degrees of freedom, load cases, ULS and SLS
combinations) and the counting degree of indeterminacy, members + restraints − 2 × nodes: it is an indication only, the engine checks
real stability.

**Data check** lists the errors that block the analysis, each with a link to the step where it is fixed; while there are any,
**Calculate** is disabled. Press **Calculate** (free): the server validates, checks for mechanisms, solves the pin-jointed model for every
load case and combination, computes reactions, equilibrium and envelope, and derives the member checks over the ULS combinations.

If the truss is a mechanism the message says **which node** moves freely and **in which direction**, with links to Geometry and Supports:
add a member or a support. The message stays the same after reloading the page.

After a successful run **Result of the last analysis** shows the engine version, the equations, the computed cases, the largest equilibrium
residual and the engine warnings. The status distinguishes **No analysis run**, **Analysis up to date** and **Results out of date**: after
an input change, recalculate.

## 8. Results

![The Results step with the axial force drawing](img/08-risultati.jpg)

Choose the case with the **Load case** menu (groups: envelope, ULS, SLS characteristic, frequent, quasi-permanent, load cases) or with the
arrows. Changing case moves the central drawing to the axial forces of that case; if you are looking at the deformed shape, it stays there.

- **Member axial forces**: N in kN, positive in tension (blue) and negative in compression (red), as in the drawing.
- **Node displacements** in mm.
- **Reactions** in kN with the sum of the reactions, the sum of the applied loads and the equilibrium check.
- **Envelope**: for every member N max and N min with the combination that gives them.

Without an up-to-date result the step says so and offers **Calculate**; an out-of-date result is shown greyed out.

## 9. Checks

![The Checks step with the utilisation drawing](img/09-verifiche.jpg)

**Check results** counts the members that are verified, not verified and not checkable (with the reason: class 4, section not allowed for
timber, missing material). **In the drawing** moves the central drawing to the utilisation view.

For every member: role, material and section, result, utilisation η with the bar (green up to 0.70, yellow up to 1.00, red above),
governing check and combination, buckling lengths in and out of plane with the source of the rule (for example «BB.1.1(2)», «user», «L»),
class and buckling curves for steel, warnings. Sort by member or by utilisation; **Open all** shows for every combination demand,
resistance, η and the intermediate values (λ, λ̄, χ or k_c, curve, N_cr, f_d, k_mod, γ_M, k_h).

A slenderness warning above 200 does not by itself change the resistance result. The **Checks** panel on the right summarises tension,
compression and buckling with the largest utilisation and the member that gives it, and lists the **Members that cannot be checked**.

![The check detail of a member with the intermediate values and a warning](img/15-verifica-dettaglio.jpg)

## 10. Report and export

![The Report and export step](img/10-relazione.jpg)

**Preview** is free and shows the Word content without the «Calculation code» block. With an up-to-date analysis, **Word report** produces the complete document for 10 credits.

The **DXF drawing** offers **Layout**, **Axial forces (envelope)**, **Deformed shape** and **Checks**. Every view costs 10 credits and carries the GeoStru signature in a comment. Result views require an up-to-date analysis. If the file is not produced, there is no charge.

## Central drawing and case selection

| View | Content | Case |
|---|---|---|
| **Layout** | nodes, members, materials, supports, loads and span | follows the current model |
| **Axial forces** | member N or N max / N min envelope | load case, combination or envelope |
| **Deformed shape** | deflected geometry and maximum displacement | load case or combination |
| **Checks** | maximum utilisation: green ≤ 0.7; yellow ≤ 1; red > 1; grey not checkable | envelope of ULS combinations |

After an input change, result views still belong to the last analysis and the status becomes **Out of date**: recalculate before using them.

## Editing from the drawing

![The inspector open on the ridge node](img/19-ispettore.jpg)

The central drawing is more than a view. In every step, **clicking a node or a member** opens a panel on the right with its data: changes are saved at once, as in the tables.

- **Node**: X and Y coordinates, support (free, pin, roller fixing y, roller fixing x) and one row per load case with **Fx** and **Fy** in kN. Fy is positive upwards, so a vertical load takes a minus sign. If there are no load cases, the panel creates one.
- **Member**: end nodes, length, slope, material, section and role.
- **Results**: with up-to-date results the member panel shows maximum and minimum N with the combination that gives them, the check outcome, the utilisation and the governing check; **Check details** opens the full calculation in the Checks step. For a supported node it shows the minimum and maximum reactions, for every node the maximum displacement in the SLS combinations.

**Several elements at once.** Shift+click (or Ctrl+click) adds a node or a member to the selection. With several nodes, the loads you type apply to all of them: it is the quick way to load the whole top chord. A field with different values stays empty with the word «mixed» and, if you leave it alone, nothing changes.

**Moving a node.** In the Layout view, drag a node: the members follow it and the coordinates snap to a round step related to the span (for example 5 cm on an 8 m truss). Hold Alt to move it without snapping.

**Undo and Redo.** The arrows at the top of the panel, or Ctrl+Z and Ctrl+Y outside the fields, undo and redo the changes made from the drawing. If the same part of the project has meanwhile been changed from a table or by the assistant, the undo is refused so as not to erase that work.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/workflow.md).*
