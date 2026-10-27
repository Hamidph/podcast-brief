# Smoke test of the five N-phase solvers (OpenFOAM-v2412): final report

Deliverable: `New.zip` (= `New/` only: `multiphaseSolversFoam/`, `Case/`, `CHANGES.md`;
build artifacts removed). The original folders were not modified (md5-checked).

Environment: OpenFOAM-v2412 was not installed; with your approval the official
package `openfoam2412-dev` 2412.260127 (dl.openfoam.com, Ubuntu 24.04) was installed.
Everything below is a real build and real runs; logs in `New/multiphaseSolversFoam/tests/logs/`.

## Per solver

| Solver | Compiled | damBreak4phase (10 steps) | Static droplet 40×40 (serial): max\|U\| step 1 → last; Laplace error core–shell / shell–carrier | Serial vs 2 procs | DAI-02 coarse, `Allrun-parallel 2` (7 steps) |
|---|---|---|---|---|---|
| multiphaseIsoAdvectorFoam | yes, 0 warnings | pass | 2.0e-4 → 1.43e-3 m/s; −19.6 % / −22.2 % (19 steps) | agree (≤ 1e-10) | pass, inflow balance 1.0000 |
| multiphasePLICFoam | yes | pass | 2.0e-4 → 1.43e-3 m/s; −19.6 % / −22.2 % (19 steps) | agree (≤ 1e-10) | pass (after β-inlet fix), 1.0000 |
| multiphaseCLSVOFFoam | yes | pass (after Heaviside fix; before: 9.4 m/s spurious jet) | 6.7e-5 → 1.04e-3 m/s; −4.1 % / −6.6 % | agree (≤ 3e-10) | pass, 1.0000 |
| multiphaseLevelSetFoam | yes | pass (ΔV ≤ 2.6e-4) | 1.8e-4 → 4.7e-4 m/s; −3.8 % / +2.1 % (34 steps) | agree (≤ 3e-10) after compact-gradient fix | pass after fixes, 0.9999 / 1.0000 |
| multiphaseIsoAdvectorLSFoam | yes | pass | 7.2e-5 → 9.8e-4 m/s; −5.0 % / −7.2 % | agree (≤ 2e-10) | pass, 1.0000 |

max|U| after ~20 steps is an early indicator only. Parallel tolerance: 1e-6 relative on
max|U| and both Δp (solvers converge to 1e-10 absolute).

## Bugs found by the tests and fixed (marked `FIX` in the source)

1. Stock multiphaseInterFoam dictionaries (DAI) unreadable → both layouts read; per-patch
   contact angles from `alphaContactAngle` (`libmultiphaseInterFoam` linked).
2. CLSVOF: Heaviside ≠ 0 in pure cells on graded meshes → spurious 9.4 m/s air jet.
3. CLSVOF (Heaviside) and LevelSet: ρ not transported by ρφ → continuity-error correction.
4. LevelSet: fatal without a linear solver in `alpha.*` → default solver.
5. LevelSet: defaults `reinitCFL 0.25, epsilon 0.75` → core +40–55 % in 34 steps → 0.05 / 1.0.
6. LevelSet: wide face gradient in the re-initialisation (predicted in Doc 4 §3.7) → volume
   growth, serial/parallel divergence, DAI shell +0.12 %/step → compact face gradient.
7. PLIC: no `beta.*` solver entry in stock fvSolution; β inherited the core's inlet values
   (`+=` is a no-op on fixedValue) → shell inlet closed → fixed.
8. All: initial φ not divergence-free → first-step inflow removed by the closure (inflow ratio
   0.875) → one-off `CorrectPhi` projection.
Also: level-set cell size now includes processor faces.

## Targeted checks
- Capillary time step: was not included; added optional `capillarySafety` (default 0 = off,
  DAI-compatible), σ only over pairs in contact; log names the active limit.
- Momentum advection: geometric/MULES solvers use Σρᵢ·αΦᵢ (consistent); fix 3 for the others.
- Parallel review: all reductions global; cellSize fixed; isoAdvection handles processor patches.

## Old results table (`tests/README.md`)
Not reproduced (100-step runs, no logs; this session ran 10 steps). Qualitatively consistent
except CLSVOF: its 179 steps at Co≈0.55 match the Heaviside bug found here.

## Unverified / next steps
Accuracy, convergence, long runs, >2 processors, 3-D, wetting. Recommended: static drop to
steady state, oscillating drop, Zalesak disk, Neumann-triangle test, full DAI-02 at 10 µm.
PLIC solver is plicRDF + isoAdvector, not PLIC-IA. All papers in the references are marked
"not verified" (none re-read); only the OpenFOAM v2412 sources are marked "read".
PDFs were regenerated from Markdown sources (`docs/src/`, build.sh) because no LaTeX source
existed; display equations, figures and some tables are image crops of the previous edition.
