---
description: "Theory of the joint MASW + H/V analysis: the H/V curve (HVSR), diffuse-field H/V, Rayleigh ellipticity, objective function, neighbourhood search and verification."
---

# Theory of the H/V analysis

This page summarises the models and criteria of the **joint MASW + H/V analysis**: what an H/V curve measures, how
MASW NX computes it from a layered model, how it combines the two measurements, how it explores the models and what
the verification checks. How to use the tab is in [Joint MASW + H/V analysis](congiunta.md), a complete case in
[H/V worked example](hv-esempio.md).

## The single-station H/V curve

A three-component station records ambient noise for a few tens of minutes. The ratio between the spectrum of the
horizontal components and that of the vertical, averaged over many windows, is the **H/V curve** (Nakamura, 1989).
On a site with a softer cover over a stiff bedrock the curve has a **peak** at the resonance frequency of the cover;
for a homogeneous layer of thickness H and velocity V~s~ over a much stiffer half-space:

$$ f_0 \approx \frac{V_s}{4H} $$

The peak therefore carries information on **thickness and contrast** of the cover, even at depths that the dispersion
of a short array does not reach. On its own, however, it does not separate V~s~ and H: a slower, thinner profile and a
faster, thicker one give the same f~0~. Dispersion, which constrains the shallow V~s~ well, resolves exactly this
ambiguity: that is why the two measurements are used together.

## Two forward models

MASW NX compares the measured curve with a theoretical quantity of the layered model, chosen with **The curve is**.

### Rayleigh ellipticity

The ratio |u~x~/u~z~| between horizontal and vertical surface displacement of the **fundamental** Rayleigh mode, from
the same Dunkin determinants that give the dispersion curves. It usually has a sharp peak near f~0~ and, for strong
contrasts, a singularity (u~z~ vanishes). Use it when the measured curve really represents the ellipticity, for
instance after a processing that isolates the Rayleigh waves.

### Diffuse-field H/V

In a **diffuse wavefield** the average energy per direction is proportional to the imaginary part of the Green's
function with coincident source and receiver (Sánchez-Sesma et al., 2011). At the surface:

$$ \left(\frac{H}{V}\right)^2 = \frac{\operatorname{Im}\left[G_{11} + G_{22}\right]}{\operatorname{Im}\left[G_{33}\right]} $$

The Green's functions of the layered medium are written as wavenumber integrals of the surface compliances for P-SV
and SH waves; MASW NX evaluates them as follows:

- the **surface impedance** is built from the half-space upwards with the waves of each layer normalised at their own
  boundary: only decaying exponentials appear, with no numerical trouble for thick layers or high frequencies;
- **damping** ξ (default 2 %, the same for P and S) enters as complex velocities c(1 − iξ): it moves the poles of the
  surface waves off the real axis and allows integrating along real slowness;
- the integral is **adaptive** (Gauss-Kronrod 7-15), with the branch points of each layer as panel edges, up to a
  slowness slightly beyond the slower of the **fundamental Rayleigh and Love modes** at that frequency.

The result contains **body waves, Rayleigh waves and Love waves**, higher modes included: it is the quantity to
compare with an ambient-noise measurement. Compared with the ellipticity it has lower, broader peaks, and damping
lowers them further.

!!! note "The integration limit"
    Near f~0~ the slowest mode is the **Love** mode, not the Rayleigh one: stopping the integral at the Rayleigh pole,
    or at a fixed slowness tied to the lowest V~s~, gets the curve wrong by up to 50 %. That is why the limit follows,
    at each frequency, the slower of the two modes.

The calculation is checked against closed forms and a second, independent calculation: constant H/V of the
half-space (1.3315 against 1.3289 for ν = 0.25, the difference due to damping), peak of a layer over bedrock at
V~s~/4H, high- and low-frequency limits, convergence as damping tends to zero. The cases are in the
[Validation](validazione.md) document.

## The objective function

### Dispersion

For each pick the residual is normalised by its uncertainty σ~i~ (half the bar v~max~ − v~min~, or 5 % where the bar is
missing); a mode the model does not have at that frequency counts as a residual of 5:

$$ M = \sqrt{\frac{\sum_i w_i \, r_i^2}{\sum_i w_i}}, \qquad r_i = \frac{v_i^{obs} - v_i^{calc}}{\sigma_i} $$

with weights w~i~ = 1, or the frequency spacing if you choose to weight the points by their spacing. If the exclusion is
on, points with wavelength beyond twice the array length are left out.

### H/V curve

Residuals are on the **logarithms**, normalised by the logarithmic uncertainty σ~ln~ (from the curve band or from
10 %), with the **Huber loss** (Huber, 1964, threshold 1.345): beyond the threshold a residual weighs linearly instead
of squared, so an anomalous stretch of the measurement does not drag the model.

$$ H = \sqrt{\frac{2}{N}\sum_j \rho(e_j)} $$

$$ e_j = \frac{\ln HV_j^{calc} - \ln HV_j^{obs}}{\sigma_{\ln,j}} $$

$$ \rho(e) = \begin{cases} e^2/2 & |e| \le 1.345 \\ 1.345\,(|e| - 1.345/2) & |e| > 1.345 \end{cases} $$

For small residuals H equals the root mean square. Logarithms make the comparison relative: a 10 % error weighs the
same on a peak of 5 and on a background of 1.

### The two together

$$ J = w_M \frac{M}{M^*} + w_H \frac{H}{H^*} $$

M\* and H\* are the minima of the two **independent searches**: dividing by them makes the two terms comparable, so
neither prevails just because of scale or number of points. With the default weights 0.5/0.5, J ≈ 1 means the joint
model sits at the minimum of both measurements. Without normalisation J = w~M~ M + w~H~ H.

## The neighbourhood search

The parameter space (the V~s~ and thicknesses that are not locked, within the bounds of the layer table) is mapped to
the unit cube. The **neighbourhood search** (Sambridge, 1999):

1. generates an initial population, uniform or by **Latin hypercube** (McKay et al., 1979), which covers each
   parameter better;
2. at each iteration takes the best models and resamples their **Voronoi cell** (the region closer to that model than
   to any other) with a Gibbs walk, one parameter at a time;
3. respects the order constraints (V~s~ not decreasing, stiffer half-space) by narrowing the interval of each step: no
   model falls outside the admissible region.

The search learns where the good models are without linearising the problem. The best model of each search is then
**refined** with the Nelder–Mead simplex (1965), and the joint search also starts from the 10 best models of the two
independent ones. The **quarter wavelength** on f~0~ only screens out of the initial population the models that are
far from the resonance; the misfit always uses the full calculation.

The three searches (dispersion only, H/V only, joint) use the same bounds and the same seed: with the same seed and
the same data the run repeats identically, whatever the number of processors.

!!! warning "A set of models is not a probability"
    The explored models are not a sample of the posterior distribution: the search concentrates where the misfit is
    low. Mean, σ and percentiles tell how much models equally compatible with the data vary, not how probable each
    one is.

## The verification

### Prediction from MASW

Up to 50 **accepted** models of the dispersion-only search (misfit within 20 % of the minimum) predict the H/V curve:
median and 5th–95th band point by point. It is a **blind** test: those models never saw the curve.

### Identifiability

The **normalised Jacobian** — derivative of each datum, divided by its uncertainty, with respect to the logarithm of
each parameter, by central differences with a 2 % step — tells how much the data feel each parameter (the
**sensitivity**, root mean square of a column). From its singular value decomposition:

- the **rank** (singular values above 10⁻³ times the largest) counts the parameter combinations the data constrain;
- the **condition number** (largest / smallest) tells how close the worst combination is to being undetermined;
- the **linearised covariance** (JᵀJ)⁺ gives the local uncertainty of each parameter and the **correlations** between
  pairs.

### Fixed assumptions

On the joint model, ν (± 0.05), the surface density (± 10 %) and the depth of the interfaces (± 10 %) are changed one
at a time, with the forward calculation only, and the shift of f~0~ and of the curve is measured.

### Summary thresholds

| Indicator | Within norm if |
|---|---|
| Observed curve inside the band predicted by MASW alone | ≥ 50 % of the points |
| Difference between computed and observed f~0~ | ≤ 10 % |
| Joint MASW and H/V misfits against the minima | ≤ 1.5 times |
| Rank of the linearised problem | equal to the number of parameters |
| Condition number | ≤ 1,000 |
| Parameter pairs with \|r\| ≥ 0.9 | none |
| Shift of f~0~ with perturbed assumptions | ≤ 15 % |
| Models with non-computable misfit | none |
| Change of the H/V with refined integration (tolerance 10⁻⁶, wider interval) | ≤ 3 % |
| Change of V~s,eq~ with weights 0.25/0.75 and 0.75/0.25 | ≤ 5 % |

An indicator "to be assessed" is not an error: it tells where to look. The thresholds qualify the consistency of the
analysis and do not replace judgement on the quality of the measurements, the physical meaning of the peak and the
geology of the site.

## Limits

- The model is **1D with horizontal layers**: topography, lateral variations and dipping layers are not represented,
  and an H/V peak due to them constrains a profile that does not exist.
- The diffuse-field H/V assumes a **diffuse** wavefield; with close, dominant noise sources (traffic, machinery) the
  measurement may depart from it. The ellipticity represents Rayleigh waves only.
- The **peak** constrains the model only if it is a stratigraphic resonance: stability in time and across windows,
  measurement quality and geology must be checked first.
- Dispersion and H/V curve must come **from the same site**.

## References

- Huber P.J. (1964). Robust estimation of a location parameter. *Annals of Mathematical Statistics*, 35, 73–101.
- McKay M.D., Beckman R.J., Conover W.J. (1979). A comparison of three methods for selecting values of input variables
  in the analysis of output from a computer code. *Technometrics*, 21, 239–245.
- Nakamura Y. (1989). A method for dynamic characteristics estimation of subsurface using microtremor on the ground
  surface. *Quarterly Report of RTRI*, 30(1), 25–33.
- Nelder J.A., Mead R. (1965). A simplex method for function minimization. *The Computer Journal*, 7, 308–313.
- Sambridge M. (1999). Geophysical inversion with a neighbourhood algorithm — I. Searching a parameter space.
  *Geophysical Journal International*, 138, 479–494.
- Sánchez-Sesma F.J. et al. (2011). A theory for microtremor H/V spectral ratio: application for a layered medium.
  *Geophysical Journal International*, 186, 221–225.

---

*Found an error on this page? [Let us know](mailto:info@geostru.ai?subject=Help%20MASW%20NX) or open a [Pull Request](https://github.com/EngSoft-Geostru/geostru-help-nx/edit/main/masw/docs/en/hv-teoria.md).*
