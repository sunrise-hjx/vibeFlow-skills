# Tutorial Selection

## Selection Principles

The goal is not to find the tutorial with the most similar name, but to find the baseline case whose physical structure, numerical algorithm, directory topology, region organization, and boundary types are closest.

## Common Families

- Single-phase incompressible steady flow
  - `simpleFoam`
  - `porousSimpleFoam`
  - `overSimpleFoam`
- Single-phase incompressible transient flow
  - `pimpleFoam`
  - `pisoFoam`
  - `icoFoam`
  - `overPimpleDyMFoam`
- Single-phase compressible steady flow
  - `rhoSimpleFoam`
- Single-phase compressible transient flow
  - `rhoPimpleFoam`
  - `rhoCentralFoam`
- Buoyancy / natural convection
  - `buoyantSimpleFoam`
  - `buoyantPimpleFoam`
  - `buoyantBoussinesqSimpleFoam`
  - `buoyantBoussinesqPimpleFoam`
- Two-phase / free surface
  - `interFoam`
  - `interIsoFoam`
  - `interPhaseChangeFoam`
- Eulerian multiphase
  - `twoPhaseEulerFoam`
  - `multiphaseEulerFoam`
- Heat transfer / multi-region
  - `chtMultiRegionFoam`
  - `chtMultiRegionSimpleFoam`
- Combustion / species
  - `reactingFoam`
  - `XiFoam`
  - `rhoReactingFoam`
- Particles / sprays
  - `kinematicParcelFoam`
  - `reactingParcelFoam`
  - `sprayFoam`
  - `MPPICFoam`
- Dynamic mesh / overset
  - `overPimpleDyMFoam`
  - `overInterDyMFoam`
  - `SRFPimpleFoam`
- Adjoint optimization
  - `adjointOptimisationFoam`

## Selection Priority

1. Physical category matches.
2. Steady/transient algorithm matches.
3. Single-region / multi-region / multi-world topology matches.
4. Dynamic mesh, overset, rotating frame, phase change, combustion, or Lagrangian particles are represented when needed.
5. Initial-field layout matches.
6. Mesh and geometry topology are close.
7. Boundary-condition types are close.
8. Preprocessing and run script chain are close.
9. Monitoring objectives are close.

## Directory Topology Takes Priority Over Filename Similarity

When selecting a tutorial, directory structure is a first-class criterion. Check at least:

- Whether `Allrun` exists.
- Whether `Allclean` exists.
- Whether `Allrun.pre` exists.
- Whether it uses `0.orig/` or directly maintains `0/`.
- Whether `constant/<region>/` and `system/<region>/` exist.
- Whether nested subcase directories exist.
- Whether root scripts schedule subcases.
- Whether a `common/` shared database exists.

If the solver name is the same but directory topology is very different, prefer the tutorial with closer topology, then adjust solver parameters.

## Typical Patterns in Local Source

Sampling local `$WM_PROJECT_DIR/tutorials` suggests several common patterns.

### Pattern A: Complete Single-Region Case

Typical structure:

```text
case/
|-- Allrun
|-- Allclean
|-- 0.orig/
|-- constant/
`-- system/
```

Suitable for:

- Most single-region steady or transient flows.
- VibeFlow cases that need clear initial-field management.

### Pattern B: Single-Region Case + Independent Preprocessing Chain

Typical structure:

```text
case/
|-- Allrun
|-- Allclean
|-- Allrun.pre
|-- 0.orig/
|-- constant/
`-- system/
```

Suitable for:

- `snappyHexMesh`.
- Overset preprocessing.
- Complex geometry import and patch/zone construction.

### Pattern C: Root Directory Scheduling Multiple Subcases

Typical structure:

```text
rootCase/
|-- Allrun
|-- Allclean
|-- Allrun.pre
|-- childCaseA/
|   |-- Allrun.pre
|   `-- system/
`-- childCaseB/
    |-- Allrun
    |-- Allclean
    |-- 0.orig/
    |-- constant/
    `-- system/
```

Suitable for:

- Overset background mesh plus moving-body mesh assembly.
- Upstream subcases that generate inputs and then drive the main case.

### Pattern D: Multi-Region Case

Typical structure:

```text
case/
|-- Allrun
|-- Allclean
|-- Allrun.pre
|-- 0.orig/
|   `-- <region>/...
|-- constant/
|   |-- regionProperties
|   `-- <region>/...
`-- system/
    |-- controlDict
    |-- decomposeParDict
    `-- <region>/...
```

Suitable for:

- `chtMultiRegionFoam`.
- Multiple fluid regions plus multiple solid regions.
- Cases requiring `splitMeshRegions` or region-aware dictionaries.

### Pattern E: Shared Database / Multi-World

Typical structure:

```text
case/
|-- common/
|   |-- constant/
|   `-- system/
|-- left/
|   |-- 0.orig/
|   |-- constant/
|   `-- system/
`-- right/
    |-- 0.orig/
    |-- constant/
    `-- system/
```

Suitable for:

- Tutorials that are inherently multi-world / shared-database cases.
- Not suitable as the default template for ordinary VibeFlow cases.

## Selection Recommendations

### Prefer Reuse When

- The physical model matches the target case.
- Directory topology also matches.
- Patch / region semantics are close.
- The `Allrun` / `Allclean` workflow is close to the target case.
- The tutorial already contains the needed mesh helper dictionaries.

### Reuse Is Possible but Structure Needs Cleanup When

- The tutorial's physical model is right, but `Allrun` or `Allclean` is missing.
- The tutorial directly maintains `0/`, while VibeFlow needs stable initial-field restoration.
- The tutorial has no explicit `checkMesh`, `restore0Dir`, or `decomposePar`.

In this case, reuse its numerical and physical settings but complete the VibeFlow standard structure.

## When Not to Reuse a Tutorial Directly

- Geometry is extremely different.
- Patch / region semantics are completely different.
- The tutorial uses a different physical model category.
- The current case has dynamic mesh, multi-region behavior, or phase change, while the tutorial does not.
- The current case must rely on nested subcases or a shared database, while the tutorial is a pure single-region flat case.
- The tutorial directory is too minimal, lacks run scripts and structural information, and is not suitable as a long-term template.

## Official Resources

- OpenFOAM documentation home: https://doc.openfoam.com/
- Case structure: https://doc.openfoam.com/2212/fundamentals/case-structure/
- Turbulence: https://doc.openfoam.com/2312/tools/processing/models/turbulence/
- Thermophysical: https://doc.openfoam.com/2212/tools/processing/models/thermophysical/
- Mesh motion: https://doc.openfoam.com/2312/tools/processing/mesh-motion/
