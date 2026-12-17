# Quick start

**File → New project** opens a roof truss that is ready to analyse: **8 m** span, **1.6 m** ridge height, four panels, **S275** steel, **HE 100 A** chords and **2L 50×5 s10** double-angle web members. Roof covering and snow loads act at the top chord nodes.

## 1. Open New project

Open [Truss NX](https://nx.geostru.ai/truss/) and choose **File → New project**. If the current project has changes that are not saved in a file, the program asks whether you want to save them first.

The project has eight nodes, thirteen members, a pin on the left and a roller on the right. Self-weight is enabled. The **Roof covering** and **Snow** load cases and NTC 2018 combinations are already present.

![The File menu with New project, Open, Save and the examples](img/12-menu-file.jpg)

## 2. Check the model

Go through the steps on the left:

1. **Project**: name of the work, title-block data and default timber service class. The code is NTC 2018 with EC3 and EC5.
2. **Geometry**: node coordinates, member ends and roles. Select nodes and members in the central drawing.
3. **Materials and sections**: S275, HE 100 A and 2L 50×5 s10. Check the assignments and initially leave buckling lengths automatic.
4. **Supports**: node 1 has Ux and Uy restrained; node 5 has Uy only.
5. **Loads**: roof covering is G2 and snow has its own category. Fy is negative because the y axis points upwards.
6. **Combinations**: check γ and ψ factors and the generated matrix.

A step with missing or invalid data is marked **To be corrected**. Messages identify the field and reason.

## 3. Run the analysis

Open **Analysis** and press **Calculate**. The operation is free.

The server validates the project, solves all load cases and combinations and derives the ULS member checks. If the truss is a mechanism or a value is invalid, the analysis stops with an explicit message. Correct the indicated step and try again.

![The Analysis step after a successful run](img/07-calcolo.jpg)

## 4. Read results and checks

Use **Drawing views** in the centre:

- **Axial forces**: axial force N in kN, positive in tension and negative in compression;
- **Deformed shape**: deflected geometry with magnified displacements;
- **Checks**: maximum member utilisation over the ULS combinations;
- **Layout**: geometry, supports and loads.

With **Case**, choose a load case, a combination or **Envelope (N max / N min)** for axial forces. The **Checks** panel on the right states whether all members are satisfied, at least one is not satisfied, and which members cannot be checked.

Utilisation is η = |N|/resistance: a member is verified if η ≤ 1. The **Checks** step shows the governing combination and check for every member.

![The Checks step with the outcome and the utilisation of the members](img/09-verifiche.jpg)

## 5. Preview and report

Open **Report and export**. **Preview** is free and shows the Word content in the central column, without the «Calculation code» block.

With an up-to-date analysis, **Word report** downloads the complete document and uses **10 credits**. The **Layout**, **Axial forces (envelope)**, **Deformed shape** and **Checks** drawings are available in DXF at **10 credits per view**. An output that is not produced is not charged.

![The Report and export step with the report preview](img/10-relazione.jpg)

## 6. Save

Use **File → Save as…** to download a `.trussnx`, or save to **GeoDropbox**. The file contains inputs, not results: recalculate after opening, free of charge. Do not leave your only copy in the session, which expires after 30 minutes of inactivity.

## 7. Generate a Warren truss

To build a Warren truss from scratch:

1. open **Geometry → Generate from a type**;
2. choose **Warren**;
3. for example, set **Span 10 m**, **Ridge height 2 m**, **Overhang 1 m** and **Height at support 1 m**;
4. choose the initial chord and web member materials and sections;
5. check **Preview** and the counts: these parameters give **20 nodes, 37 members and 3 reactions**;
6. press **Replace geometry** and confirm.

Replacement replaces nodes, members and supports and removes existing nodal loads. Load cases, combinations, materials, libraries and options are kept. After generating the Warren truss, re-enter the nodal loads, check the combinations and run the analysis.

!!! tip "Ask the assistant"
    The **Assistant** button opens the chat. You can ask it to generate a Warren truss, run the analysis and explain the governing member. Generation and analysis are free; the assistant message costs 3 credits.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/quickstart.md).*

![Preview of the generated Warren truss: 20 nodes, 37 members, 3 reactions](img/13-generatore-warren.jpg)
