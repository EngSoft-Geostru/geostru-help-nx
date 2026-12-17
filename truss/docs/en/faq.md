# Frequently asked questions

**Does analysis use credits?**
No. Analysis, checks, generator, on-screen drawings and report preview are free. You pay for the Word report, every DXF view and assistant messages. See [Credits](crediti.md).

**Why is my truss a mechanism?**
The count 2n − (m + r) can show too few supports or members, but even a correct count does not exclude a mechanism. Check isolated nodes, panels without diagonals, missing supports and free directions. If the engine identifies node and direction, add a member or support that removes that specific motion, without introducing duplicate members.

**Why is a member «not checkable» rather than simply «not verified»?**
«Not verified» means calculated resistance is exceeded: η > 1. «Not checkable» means data is missing or the method does not cover the case: class 4 in compression, invalid section, missing material, invalid buckling length, no ULS combinations or unavailable forces. Read the reason in the Checks step.

**What should I do with a class 4 section?**
Truss NX does not calculate effective area. In compression the member remains not checkable; do not interpret this as a completed negative check. Choose a class 1–3 section or perform a suitable separate class 4 check. In tension only, class does not block the check.

**How do I assign out-of-plane restraints?**
In **Materials and sections**, **Member assignments** table, enter the effective lateral restraint spacing in metres in **Out-of-plane l₀**. Default l₀ = L assumes a restraint at every node. If restraints occur only at some nodes, the value must represent actual spacing according to the adopted scheme. **In-plane l₀** remains automatic if left blank.

**Why does Annex BB reduce my member buckling length?**
Because **Appendix BB reductions · EC3** is enabled and member role and shape match an automatic rule. Conditions assume chords restrain member ends and connections have at least two bolts or a weld. If these are not satisfied, disable reductions or assign l₀ explicitly. See [Buckling](teoria.md#buckling).

**Why does an l₀ override change angle treatment too?**
For a single-angle web member, BB.1.2 effective slenderness applies only with automatic lengths. An override, even in one plane, disables that transformation for the whole member; the other plane still keeps its automatic length if not overridden.

**Why are there so many combinations?**
Every variable action leads in turn; the generator considers unfavourable and favourable permanent actions, accompanying variable actions present or absent, and four ULS/SLS types. Load cases in the same category remain alternatives and maintenance is not combined with snow and wind. Duplicate combinations are removed.

**What does «Generate combinations» preserve?**
It replaces generated combinations that have not been edited. It keeps manual combinations and generated combinations subsequently edited, appending them at the end, and removes duplicates. Editing a cell of a generated combination marks it as **edited**.

**Why are checks missing even though analysis succeeded?**
Member checks use **ULS** combinations only. If you calculated only load cases or SLS combinations, analysis can be valid but there are no ULS actions to check. Generate or add ULS combinations and recalculate.

**Why does a combination with lower N govern timber?**
Because kmod depends on the shortest duration among actions present with non-zero factors. A permanent combination can have lower design resistance than a short-term one; utilisation can therefore be higher even with lower |N|. Check kmod, service class and γM in the details.

**How do I enter a roof load in kN/m²?**
First reduce it to nodal forces, allowing for spacing and tributary areas, then enter Fx and Fy in the Loads step. The model does not apply distributed loads to members and does not calculate local bending. For gravity, Fy is negative.

**Does self-weight cause member bending?**
No. Weight A·L·γ is split equally between the two end nodes. This is consistent with the pin-jointed bar model, but it does not check local bending of a continuous chord or a member loaded between nodes.

**Why is there a slenderness warning above 200 when the member is verified?**
Slenderness above 200 in compression is reported as a geometric warning. It does not by itself change η or the resistance result. Assess it together with buckling lengths, restraints and code criteria.

**Why does the «Unassigned» role matter?**
Because role determines automatic steel buckling lengths. Without a role the program uses l₀ = L and reports a warning when a BB choice is needed. Assign top chord, bottom chord, vertical or diagonal before interpreting checks.

**Does Truss NX check SLS deflections?**
No. It calculates displacements for SLS combinations and reports the maximum per combination, but does not compare them with a limit. The designer must perform that check.

**Does Truss NX check bolts, welds and timber connections?**
No. Connections and node eccentricities are excluded. Automatic buckling-length rules assume certain connection conditions, but do not constitute a connection check.

**Why do results change after importing a .tsl?**
Saved results are not imported. The project is recalculated to NTC 2018, EC3 and EC5 with previous engine defects corrected. Read the report, assign roles and service classes, and check categories imported as generic variable.

**Why is the result «out of date»?**
You changed an input used by the analysis. Press **Calculate** again. The report and DXF result views require an up-to-date analysis.

**Where is the project saved?**
Changes in the steps are saved automatically in the session: «Changes saved», bottom left, refers to that. To keep your work use the **Save** button in the top bar (or **File → Save as…**) to `.trussnx`, or **GeoDropbox**. The session expires after 30 minutes of inactivity.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/faq.md).*
