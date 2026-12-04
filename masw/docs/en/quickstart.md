# Quick start (5 minutes)

Take the full tour with the desktop example project: **24 traces** at 1 m spacing, source
6 m from the first geophone, the dispersion curve picked on three modes, a single-station H/V
curve and the **joint MASW + H/V analysis** already run. You do not need to load anything.

## 1. Open the example

Go to [nx.geostru.ai/masw](https://nx.geostru.ai/masw/) with your GeoStru account. Open the
**Traces** tab and press **Load the example**, or open the **File** menu and choose **Open
the example**. If the session already holds a project with unsaved changes, a strip under the
bar asks what to do: **Save first**, **Continue without saving** or **Cancel**.

## 2. Look at the traces

The **Traces** tab shows the **seismogram**: the 24 traces side by side, time running down,
and the red square of the **Source** to the left of the first geophone. In the
**Acquisition** card you read the sampling interval dt = 0.0005 s, the spacing dx = 1 m and
the **Source offset** of 6 m.

The mouse wheel on the seismogram zooms the time axis; **Fit** goes back to the full view.
See [Traces](tracce.md).

## 3. Look at the spectrum and the picking

Open the **Spectra** tab. The **Phase velocity – frequency spectrum** map is already
computed: frequency on the horizontal axis, phase velocity on the vertical axis, maximum
energy in red. The coloured diamonds are the **picked** points, one colour per mode; the
**Dispersion curve** table on the right lists the points of the mode chosen in the **Mode**
drop-down.

![Spectra tab of the example: f-v map with the picked points on three modes and the dispersion curve table of mode 0](img/26-esempio-spettri.png)

Moving the cursor over the map shows f, v and the wavelength λ = v/f in the line at the
bottom of the chart. See [f-v spectrum and picking](spettri.md).

## 4. Read the inversion

Open the **Inversion** tab. At the top is the **Initial model**: six layers with
thicknesses, initial V~s~ and the bounds within which the inversion searched them. Below is
the solution navigator: **Solution 1 / 200**, the best one, with **Misfit 1.0029** and
**Error % 0.212 %**. They are the solutions of the joint analysis, which replace those of the
inversion: the misfit is that of the joint objective function, the percentage error is on the
picking.

![Inversion tab of the example: six-layer initial model, navigator with solution 1 of 200, misfit 1.0029 and error 0.212 %](img/27-esempio-inversione.png)

Scroll down: the three charts show the f-v map with the theoretical curves of the solution,
the observed and computed curves, and the **Vs profile**. Hover over the profile to read
depth, V~s~ and layer. Further down are the **Model of the selected solution** table and the
stratigraphic column. See [Inversion](inversione.md).

## 5. Look at the joint MASW + H/V analysis

Open the **MASW + H/V** tab. At the top is the example's **H/V curve**, with f~0~ = 4.35 Hz;
further down the comparison between the observed curve and the model, and the results of the
three searches: the joint one finds f~0~ at 4.40 Hz. **Analysis verification** tells, indicator
by indicator, what is within norm and what needs assessing.

![MASW + H/V tab of the example: observed H/V curve with the curves of the three searches and the three Vs profiles](img/31-congiunta-risultati.png)

See [Joint MASW + H/V analysis](congiunta.md).

## 6. Read the category

Open the **Soil category** tab. With the foundation at 0 m the example gives
**V~s,eq~ = 290.30 m/s**, **H = 30 m** and category **C** under NTC 2018; the category row is
highlighted in the table.

![Soil category tab of the example: category C, foundation depth 0 m, Vs,eq 290.30 m/s and H 30 m, NTC 2018](img/28-esempio-categoria.png)

Try typing **3** in **Foundation depth**: V~s,eq~ is recomputed below the foundation. Press
**NTC 2008** for the classification based on V~s,30~. See
[Soil category and parameters](categoria.md).

## 7. Look at the report

Open the **Report** tab. On the right the **Preview** shows the laid-out document, free of
charge: scroll through it. When it is right, **Generate Word** downloads the `.docx`.

!!! note "This action uses credits"
    **Generate Word**, **Export DXF**, **Export PDF**, **Run inversion** and **Start the joint
    analysis** use NX credits;
    everything else in this guide is free. If the operation fails nothing is charged.

## 8. Save the project

**File → Save as…** (Ctrl+Shift+S) saves the project to a `.maswnx` file on your computer;
from then on **File → Save** (Ctrl+S) overwrites the same file. Do it before closing: the
project lives on the server only for the duration of the session.

## With your own data

- **You have the recorded traces**: **File → New project**, then the [Traces](tracce.md) tab
  to load them; in the [Spectra](spettri.md) tab press **Compute** and then **Automatic** for
  a first picking to check; in the [Inversion](inversione.md) tab press **Propose layers** and
  then **Run inversion**.
- **You have an Easy-MASW desktop project** (`.mswx`): **File → Open…**. Traces, picking,
  layers and solutions come with the file. See
  [Files, desktop projects and GeoDropbox](file.md).
- **You already have the dispersion curve** (for example in a spreadsheet): copy the f, v and,
  if present, mode columns, and paste them into the **Dispersion curve** table. See
  [f-v spectrum and picking](spettri.md#copy-and-paste).

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai?subject=Help%20MASW%20NX) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/masw/docs/en/quickstart.md).*
