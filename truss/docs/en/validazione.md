# Validation and limits

Validation documents scope, theoretical basis, test cases and known deviations of the calculation code. It helps the designer assess program reliability as required by clause 10.2 of NTC 2018.

It is not certification: no third-party body is involved. It does not replace checking of the model, data and results by the designer who signs the project.

The general reference is [Calculation code validation](https://geostru.ai/en/validation/). Engine version **1.2.0** and the application version are printed in the «Calculation code» block of every report.

## What has been tested

- **FEM against closed forms**: isostatic triangle, Pratt truss, cantilever, statically indeterminate system with different areas, self-weight at nodes and combinations with decimal factors; mechanisms, reactions, equilibrium and precision are also tested.
- **Port parity**: comparison with the desktop oracle and displacements saved in two `.tsl` files.
- **Sections**: HE 100 A with analytical root-radius integration and five profiles against tabulated values, including angle minimum axis and radius of gyration.
- **Checks by hand calculation**: HE 100 A S275 compression and buckling, tension with net area, square hollow section, C24 timber with kmod and kc, GL24h glulam with kh.
- **Combinations**: NTC 2018 factors and rules recalculated by hand, including category alternatives, maintenance and preservation of manual combinations.
- **Generator**: rank and static determinacy of the eight types, coordinates, invalid parameters and comparison with available examples.

## Main deviations

| Test | Documented result |
|---|---|
| Closed-form FEM cases | maximum relative deviation 6.6·10⁻¹⁵ |
| Correct mode against double-precision oracle | maximum relative deviation 2.8·10⁻¹⁴ |
| Displacements saved by desktop, parity mode | maximum relative deviation 1.6·10⁻⁷ |
| Profiles against tables | within 0.5 % on area and 1 % on moments; maximum 0.32 % on the reported principal moments |
| HE 100 A S275, hand check | maximum relative deviation 4.3·10⁻⁶ |
| SHS 100×5 against rounded table values | −0.20 %, explained by actual geometry |
| 21 saved timber checks, parity mode | maximum deviation 7.6·10⁻⁸ |
| Combinations and generator | expected rules and factors verified |

Section deviations arise from geometry calculated from dimensions, including radii; they are not hidden by replacing properties with values calibrated to the catalogue.

## Limits of the evidence

Parity with the actual desktop application is available for displacements of two projects with **self-weight only**. User loads and combinations are tested with closed forms and the oracle; parity proves that the port reproduces the reference, not that the reference itself is correct.

For steel, the main independent evidence is the hand calculations. Published complete cases cover HE 100 A and SHS 100×5; they are not an exhaustive proof of every section, curve or Annex BB arrangement.

## Scope

Truss NX analyses **plane** pin-jointed trusses with two translations per node. It performs first-order linear elastic analysis, self-weight, nodal loads, NTC 2018 combinations and N envelope. It checks members over ULS combinations:

- S235, S275, S355 and S450 steel: class, gross and net tension, compression and flexural buckling in both planes;
- solid timber and glulam: tension with kh, compression, buckling with kc, kmod and γM;
- I/H, single and double angles, hollow sections, solid and generic sections with properties calculated from dimensions.

## Limits affecting design

- nodal loads only and no local bending;
- no global second order, nonlinearity or overall instability;
- connections, node eccentricities and angles connected by one leg not checked;
- class 4 in compression not checkable, without effective area;
- SLS displacements calculated but not compared with deflection limits;
- flexural buckling only, without torsion, flexural-torsion, lateral-torsion or N-M;
- vertical section axis in the plane and no member rotation;
- solid timber only, without bending, shear, fire or deferred deformation checks;
- no seismic, EQU or GEO combinations and one γQ for variable actions;
- out-of-plane default L: the designer must assign actual restraint spacing;
- dense solver suitable for usual truss sizes, not large models.

## Differences from .tsl files

The user engine uses double precision and corrects desktop defects; parity mode is reserved for tests. A reopened project can therefore give different and more severe results, particularly for timber buckling, centroidal properties, kmod, γM, buckling lengths and classification. Results saved in `.tsl` are not imported.

## Reproduction

Cases are in the Truss solution test suite and run with:

```bash
export PATH=/usr/local/share/dotnet:$PATH
cd Truss
dotnet test Truss.sln
```

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/truss/docs/en/validazione.md).*
