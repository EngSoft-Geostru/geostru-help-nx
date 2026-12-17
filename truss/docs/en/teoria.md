# Theory

This page summarises the Truss NX analysis model and member checks. The references are **NTC 2018**, **EN 1993-1-1 (EC3)** for steel and **EN 1995-1-1 (EC5)** for timber. Engine tests and limits are in [Validation and limits](validazione.md).

## Units, axes and signs

The engine uses m, m², m⁴, kN, kN/m² and kN/m³. The x axis is horizontal to the right and y vertical upwards. Axial force N is **positive in tension** and negative in compression. Utilisation is η = |N_Ed|/R_d: a member is verified if η ≤ 1.

## The pin-jointed bar model

Every member is straight, pin-ended and connected without eccentricity. It has two translational degrees of freedom at each end and axial stiffness EA/L. It transmits no moment or shear.

For a member between nodes i and j:

$$
L=\sqrt{\Delta x^2+\Delta y^2},\qquad c=\frac{\Delta x}{L},\qquad s=\frac{\Delta y}{L}
$$

The stiffness matrix in the global reference system is

$$
\mathbf{k}=\frac{EA}{L}
\begin{bmatrix}
c^2&cs&-c^2&-cs\\
cs&s^2&-cs&-s^2\\
-c^2&-cs&c^2&cs\\
-cs&-s^2&cs&s^2
\end{bmatrix}
$$

### Displacement method

Member assembly gives **K u = p**. Separating free and restrained degrees of freedom gives the reduced system; one factorisation serves all load cases. For each load case, axial force follows from displacements:

$$
N=\frac{EA}{L}\left[(u_{jx}-u_{ix})c+(u_{jy}-u_{iy})s\right]
$$

Reactions are the support forces on the nodes. The engine also checks global force and moment equilibrium. Combinations are obtained by linear superposition of displacements; N, loads and reactions use the same factors.

### Self-weight at the nodes

Member weight is A·L·γ. The model replaces it with two equal vertical forces:

$$
F_{y,i}=F_{y,j}=-\frac{A L\gamma}{2}
$$

It is G1 action with Id 1. It produces no local member bending.

### Mechanisms

A plane truss is statically determinate and stable if the equilibrium matrix has rank 2n and m + r = 2n, with n nodes, m members and r distinct restrained reactions. The count alone is insufficient: a mechanism can have the correct count. The engine therefore also checks numerical solvability and, when it identifies free motion, reports the node and direction.

This is not a nonlinear global stability analysis. Severely ill-conditioned structures may be rejected.

## NTC 2018 combinations

Default factors belong to column **STR/A1** of NTC 2018 Table 2.6.I and to Table 2.5.I. They can be edited in the Combinations step and are printed in the report.

### Partial factors γ

| Action | Unfavourable | Favourable |
|---|---:|---:|
| G1 structural permanent | 1.30 | 1.00 |
| G2 non-structural permanent | 1.50 | 0.80 |
| Q variable | 1.50 | 0.00 |

Permanent actions are all unfavourable or all favourable. The latter is needed, for example, when wind uplifts the roof.

### ψ factors and timber duration

| Category | ψ0 | ψ1 | ψ2 | Default duration |
|---|---:|---:|---:|---|
| Structural permanent G1 | — | — | — | permanent |
| Non-structural permanent G2 | — | — | — | permanent |
| Roof maintenance, cat. H | 0.0 | 0.0 | 0.0 | medium-term |
| Snow up to 1000 m | 0.5 | 0.2 | 0.0 | short-term |
| Snow above 1000 m | 0.7 | 0.5 | 0.2 | medium-term |
| Wind | 0.6 | 0.2 | 0.0 | short-term |
| Generic variable | 0.7 | 0.5 | 0.3 | medium-term |

The generic variable action uses category A values and must be adapted to the actual case. Medium-term maintenance is a conservative choice; for snow up to 1000 m, short-term is the minimum and the designer increases it when the site requires.

### ULS and SLS

The fundamental ULS combination is

$$
\gamma_{G1}G_1+\gamma_{G2}G_2+\gamma_Q Q_{k1}+\sum_i\gamma_Q\psi_{0,i}Q_{ki}
$$

Each variable load case leads in turn; the generator also adds permanent-only combinations and favourable variants.

SLS combinations are:

$$
\begin{aligned}
\text{rare: }&G_1+G_2+Q_{k1}+\sum_i\psi_{0,i}Q_{ki}\\
\text{frequent: }&G_1+G_2+\psi_{1,1}Q_{k1}+\sum_i\psi_{2,i}Q_{ki}\\
\text{quasi-permanent: }&G_1+G_2+\sum_i\psi_{2,i}Q_{ki}
\end{aligned}
$$

Load cases in the same category are alternatives. Maintenance is not combined with snow and wind. Duplicate combinations are written only once.

Member checks use **ULS only**. SLS combinations provide displacements and forces, but Truss NX does not check deflections against a limit.

## Section properties

Properties are calculated from dimensions about the **centroid**. For a polygonal outline, with

$$
d_i=x_i y_{i+1}-x_{i+1}y_i
$$

one obtains, for example,

$$
A=\frac{1}{2}\sum_i d_i,\qquad
J_x=\frac{1}{12}\sum_i\left(y_i^2+y_i y_{i+1}+y_{i+1}^2\right)d_i
$$

and similarly Jy and Jxy. A first integration locates the centroid; the second is performed about the centroid. Principal axes follow from

$$
J_{1,2}=\frac{J_x+J_y}{2}\pm\frac{1}{2}\sqrt{(J_x-J_y)^2+4J_{xy}^2}
$$

Rectangles, circles and circular hollow sections have analytical formulas. Root and toe radii of I sections, angles and rectangular hollow sections are included in the geometry. Solid and void regions of a generic section are additive and must not overlap.

### Axes relative to the truss

The vertical section axis lies in the truss plane: I sections are upright. Therefore

$$
J_x=\int_A y^2\,dA
$$

governs in-plane flexure, while

$$
J_y=\int_A x^2\,dA
$$

governs out-of-plane flexure. An individual member section cannot be rotated.

## Steel EC3: class and resistance

The catalogue includes S235, S275, S355 and S450 for thicknesses up to 40 mm. Fyk and Ftk must already be appropriate for the thickness: the name triggers no automatic reduction.

### Classification

With Fyk in MPa:

$$
\varepsilon=\sqrt{\frac{235}{f_{yk}}}
$$

| Compressed part | Class 1 | Class 2 | Class 3 |
|---|---:|---:|---:|
| Internal parts, c/t | ≤ 33ε | ≤ 38ε | ≤ 42ε |
| Outstand flanges, c/t | ≤ 9ε | ≤ 10ε | ≤ 14ε |
| Circular hollow sections, D/t | ≤ 50ε² | ≤ 70ε² | ≤ 90ε² |

Beyond class 3 limits the section is class 4. Angles are checked for h/t and (b + h)/(2t). Solid sections are class 1; a generic section is assumed class 1 with a warning in compression.

A **class 4 section in compression is not checkable**: effective area is outside the scope. In tension only, class does not block the check.

### Tension and compression

Default factors are γM0 = 1.05, γM1 = 1.05 and γM2 = 1.25. In tension:

$$
N_{pl,Rd}=\frac{A f_{yk}}{\gamma_{M0}},\qquad
N_{u,Rd}=\frac{0.9 A_{net} f_{tk}}{\gamma_{M2}}
$$

$$
N_{t,Rd}=\min(N_{pl,Rd};N_{u,Rd}),\qquad A_{net}=A(1-r)
$$

where r is the member area reduction for holes. For classes 1–3 in compression:

$$
N_{c,Rd}=\frac{A f_{yk}}{\gamma_{M0}}
$$

## Timber EC5: design resistance

Solid timber and glulam are allowed with rectangular, circular or generic **solid** sections. Hollow sections are rejected.

### kmod and γM

Design strength is

$$
f_d=\frac{k_{mod}f_k}{\gamma_M}
$$

| Duration | Service classes 1 and 2 | Service class 3 |
|---|---:|---:|
| Permanent | 0.60 | 0.50 |
| Long-term | 0.70 | 0.55 |
| Medium-term | 0.80 | 0.65 |
| Short-term | 0.90 | 0.70 |
| Instantaneous | 1.10 | 0.90 |

The kmod of a combination is that of the **shortest-duration** action present with a non-zero factor. A combination with lower force can therefore govern over one with higher force but shorter duration.

| Production | Solid timber γM | Glulam γM |
|---|---:|---:|
| Column A: without continuous control | 1.50 | 1.45 |
| Column B: with continuous control | 1.45 | 1.35 |

### Tension and compression parallel to grain

In tension:

$$
N_{t,Rd}=k_h f_{t,0,d}A
$$

For solid timber, when the largest dimension h is less than 150 mm:

$$
k_h=\min\left[\left(\frac{150}{h}\right)^{0.2};1.3\right]
$$

For glulam, when h is less than 600 mm:

$$
k_h=\min\left[\left(\frac{600}{h}\right)^{0.1};1.1\right]
$$

Otherwise kh = 1; for a generic section kh = 1. In compression without buckling:

$$
N_{c,Rd}=f_{c,0,d}A
$$

## Buckling

Buckling checks consider the **buckling length** in both planes. For steel, the default can follow EC3 Annex BB; for timber the default is l₀ = L in both planes, meaning a restraint at every node. A user-assigned length replaces only the specified plane.

### Steel: flexural buckling

For each plane:

$$
N_{cr}=\frac{\pi^2 EJ}{l_0^2},\qquad
\bar{\lambda}=\sqrt{\frac{A f_{yk}}{N_{cr}}}
$$

$$
\Phi=\frac{1}{2}\left[1+\alpha(\bar{\lambda}-0.2)+\bar{\lambda}^2\right]
$$

$$
\chi=\min\left\{1;\frac{1}{\Phi+\sqrt{\Phi^2-\bar{\lambda}^2}}\right\},\qquad
N_{b,Rd}=\frac{\chi A f_{yk}}{\gamma_{M1}}
$$

χ = 1 is used if λ̄ ≤ 0.2 or N_Ed/N_cr ≤ 0.04. Geometric slenderness above 200 generates a warning in compression without by itself changing the resistance result.

| Curve | a0 | a | b | c | d |
|---|---:|---:|---:|---:|---:|
| Imperfection factor α | 0.13 | 0.21 | 0.34 | 0.49 | 0.76 |

The curve depends on shape, axis, thickness, manufacturing route and steel grade; it can be overridden for each plane. Single angles are also checked about the minimum principal axis.

### Buckling lengths and Annex BB

With BB reductions enabled and no overrides:

| Material, role and shape | In-plane l₀ | Out-of-plane l₀ | Reference |
|---|---:|---:|---|
| Steel, I/H chord | 0.9 L | L | BB.1.1(2) |
| Steel, hollow-section chord | 0.9 L | 0.9 L | BB.1.3(1) |
| Steel, other chord | L | L | BB.1.1(1) |
| Steel, web member other than angle or hollow section | 0.9 L | L | BB.1.1(4) |
| Steel, single or double angle web member | L | L | BB.1.2 |
| Steel, hollow web member not welded around full perimeter | L | L | BB.1.3(2) |
| Steel, hollow web member welded around full perimeter | 0.75 L | 0.75 L | BB.1.3(3) |
| Steel, unassigned role or BB disabled | L | L | default |
| Timber | L | L | restraint at every node |

The reductions assume that chords restrain web member ends and connections have at least two bolts or a weld. Out-of-plane L assumes a lateral restraint at every node. If actual restraints are farther apart, enter their spacing in **Out-of-plane l₀**.

For single-angle web members only, with BB enabled and no overrides, effective slenderness is

$$
\bar{\lambda}_{eff}=0.35+0.7\bar{\lambda}
$$

about the minimum axis and

$$
\bar{\lambda}_{eff}=0.50+0.7\bar{\lambda}
$$

in the two planes. An override, even in one plane only, disables this transformation for the whole member. Automatic rules do not check actual connections or eccentricities.

### Timber: column buckling

For each plane, with radius of gyration i:

$$
\lambda=\frac{l_0}{i},\qquad
\lambda_{rel}=\frac{\lambda}{\pi}\sqrt{\frac{f_{c,0,k}}{E_{0,05}}}
$$

$$
k=\frac{1}{2}\left[1+\beta_c(\lambda_{rel}-0.3)+\lambda_{rel}^2\right]
$$

$$
k_c=\min\left\{1;\frac{1}{k+\sqrt{k^2-\lambda_{rel}^2}}\right\},\qquad
N_{b,Rd}=k_c f_{c,0,d}A
$$

kc = 1 is used if λrel ≤ 0.3. βc is **0.2 for solid timber** and **0.1 for glulam**. The default l₀ = L in both planes must be changed when out-of-plane restraints are not present at every node.

## Resistance model limits

Excluded are member bending and shear, global second-order effects, torsional or flexural-torsional buckling, N-M interaction, connections and eccentricities, class 4 effective area, deflection checks, seismic combinations, elastic supports and imposed settlements. Timber excludes deferred deformation, compression perpendicular to grain, lateral buckling and fire design.

## Bibliography

- D.M. 17/01/2018, *Norme tecniche per le costruzioni* (NTC 2018), §2.5.3, §4.2, §4.4, §11.3 and §11.7.
- Circolare 21/01/2019 no. 7 C.S.LL.PP., *Instructions for the application of NTC 2018*.
- EN 1993-1-1:2005 + AC:2009, *Eurocode 3 — Design of steel structures — General rules and rules for buildings*.
- EN 1995-1-1:2004 + A2:2014, *Eurocode 5 — Design of timber structures — General rules and rules for buildings*.
- EN 1991-1-1:2002 + AC:2009, *Eurocode 1 — Actions on structures*, §3.3.2.
- EN 338:2016, *Structural timber — Strength classes*.
- EN 14080:2013, *Timber structures — Glued laminated timber and glued solid timber — Requirements*.
- Przemieniecki J.S., *Theory of Matrix Structural Analysis*, McGraw-Hill, 1968.
- Bathe K.J., *Finite Element Procedures*, Prentice Hall, 1996.
- Ballio G., Mazzolani F.M., *Strutture in acciaio*, Hoepli, Milan.
- Piazza M., Tomasi R., Modena R., *Strutture in legno*, Hoepli, Milan, 2005.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/teoria.md).*
