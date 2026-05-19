# Dictionary Mapping

## Structure-Level Mapping

First derive the OpenFOAM case structure from the unified physical/numerical description in `0-caseDict/caseDict`, then generate concrete dictionaries. Do not require OpenFOAM-specific fields such as `simpleFoam`, `fvSchemes`, or `controlDict` to appear directly at the top level of `caseDict`.

- `physicalProblem`
  - Determines the OpenFOAM solver family: incompressible/compressible, multiphase, heat transfer, reaction, dynamic mesh, particles, and so on.
  - Influences tutorial selection, region topology, dynamic mesh / overset / CHT structures, and related layout.
- `materials`
  - Maps to property files such as `transportProperties`, `thermophysicalProperties`, and `phaseProperties`.
- `regions`, `interfaces`
  - Determine single-region, multi-region, `regionProperties`, coupled patches, AMI, mapped wall, overset, and other topology.
- `boundariesLoadsInitials`
  - Determines the `0.orig/` or tutorial-equivalent initial-field layout and each field's OpenFOAM boundary condition.
- `mesh`
  - Determines the mesh chain: `blockMeshDict`, `snappyHexMeshDict`, Gmsh conversion, `createPatch`, `topoSet`, and related tools.
- `numericalMethod`
  - Maps to `controlDict` time controls, `fvSchemes`, `fvSolution`, PIMPLE/SIMPLE/PISO controls, and parallel decomposition.
- `execution`
  - Determines `Allrun`, `Allrun.pre`, `Allclean`, serial/parallel execution, restarts, monitoring, and log organization.
- `postProcessing`
  - Maps to `controlDict.functions`, `system/sample`, additional `postProcess` commands, and output directories.

## Main Mapping from `caseDict` to OpenFOAM Files

- `physicalProblem.problemClass`, `physicalProblem.governingModels.fluid`
  - `application` in `system/controlDict`
  - Tutorial family selection
- `physicalProblem.governingModels.fluid.turbulence`
  - `constant/turbulenceProperties`
- `physicalProblem.governingModels.thermal`
  - `constant/thermophysicalProperties`
  - `constant/radiationProperties`
- `physicalProblem.governingModels.fluid.multiphase`
  - `constant/phaseProperties`
  - `0.orig/alpha.*`
- `physicalProblem.governingModels.fluid.compressibility`
  - `transportProperties` or `thermophysicalProperties`
- `physicalProblem.governingModels.meshMotion` or `physicalProblem.coupledPhysics.meshMotion`
  - `constant/dynamicMeshDict`
  - `0.orig/pointDisplacement`
- `materials.entries`
  - `constant/transportProperties`
  - `constant/thermophysicalProperties`
  - Region-specific material dictionaries
- `regions`
  - `constant/regionProperties`
  - `constant/<region>/`
  - `system/<region>/`
- `interfaces`
  - cyclic, cyclicAMI, mappedWall, regionCoupled, and overset patch settings
- `boundariesLoadsInitials.boundarySets`
  - `boundaryField` entries in `0.orig/<field>`
- `boundariesLoadsInitials.initialConditions`
  - Initial fields under `0.orig/`
  - `setFieldsDict` or mapped/restart initial fields
- `mesh`
  - `system/blockMeshDict`
  - `system/snappyHexMeshDict`
  - `system/topoSetDict`
  - `system/setFieldsDict`
  - `system/createPatchDict`
  - `system/surfaceFeatureExtractDict`
- `numericalMethod.timeControl`
  - `system/controlDict`
- `numericalMethod.formulation/stabilization/spatialOrder/temporalOrder`
  - `system/fvSchemes`
- `numericalMethod.linearSolver/nonlinearSolver/preconditioner/convergenceCriteria`
  - `system/fvSolution`
- `numericalMethod.parallel`
  - `system/decomposeParDict`
- `postProcessing.objectives/dataExtraction/visualization`
  - `system/controlDict.functions`
  - `system/sample` or `system/sampling`

## Script-Level Mapping

### `Allrun`

`Allrun` is not merely "execute one solver". It maps `execution`, `mesh`, `numericalMethod`, and post-processing triggers into a fixed execution sequence.

Common mappings:

- `mesh.meshSource=generated` with a regular background mesh
  - Call `blockMesh` in `Allrun` or `Allrun.pre`.
- `mesh` requires geometry splitting, cellZone generation, or patch renaming
  - Use `topoSet`, `createPatch`, and `changeDictionary`.
- `mesh` requires snappy or surface feature extraction
  - Use `surfaceFeatureExtract` and `snappyHexMesh`.
- `regions` or `interfaces` require multi-region setup
  - Use `splitMeshRegions`, `regionProperties`, and `changeDictionary -region ...`.
- `numericalMethod.parallel`
  - Use `decomposePar`.
  - Use `runParallel $(getApplication)`.
  - Use `reconstructPar`.
- `boundariesLoadsInitials.initialConditions`
  - Use `restore0Dir` or `setFields`.
- `postProcessing`
  - Configure `controlDict.functions`.
  - Add extra `postProcess` calls at the end of `Allrun` when needed.

### `Allrun.pre`

Prefer moving work into `Allrun.pre` when:

- Mesh generation is clearly longer than one solver run.
- Initial fields must be restored before region splitting or `changeDictionary`.
- The root case only coordinates multiple subcases.
- An upstream mesh or background mesh must be generated before entering the main case.

### `Allclean`

`Allclean` mainly removes runtime artifacts rather than rolling back configuration.

At minimum it covers:

- Time directories
- `processor*`
- `postProcessing/`, `VTK/`, and `ParaView*`
- Log files
- Runtime-generated `constant/polyMesh`

Common additional cleanup:

- `constant/cellToRegion`
- Region meshes under `constant/*/polyMesh`
- Snappy intermediate files
- Custom sampling directories or external post-processing caches

## Common Fields to OpenFOAM Field Files

- Incompressible flow
  - `U`, `p`, `k`, `epsilon`, `omega`, `nut`, `nuTilda`
- Buoyant / thermal flow
  - `U`, `p_rgh`, `T`, `k`, `epsilon`, `omega`, `alphat`
- Two-phase free surface
  - `U`, `p_rgh`, `alpha.water`, `alpha.air`
- Multi-species / combustion
  - `O2`, `N2`, `CH4`, `CO2`, `H2O`, `Y*`
- Dynamic mesh
  - `pointDisplacement`

Whether a field must be generated is jointly determined by `physicalProblem`, `materials`, and `boundariesLoadsInitials`.

## Common Function Objects

- `probes`
- `forceCoeffs`
- `forces`
- `fieldMinMax`
- `yPlus`
- `wallShearStress`
- `sample`
- `sets`
- `writeDictionary`

## Script Implementation Recommendations

- `Allrun` should preferentially source `${WM_PROJECT_DIR}/bin/tools/RunFunctions`.
- `Allclean` should preferentially source `${WM_PROJECT_DIR}/bin/tools/CleanFunctions`.
- When `0.orig/` exists, restore `0/` through `restore0Dir` by default.
- Prefer `runParallel` over handwritten `mpirun` for parallel runs.
- Prefer `getApplication` to read the solver name from the generated `system/controlDict` when a solver name is needed.

## Official Resources

- controlDict: https://doc.openfoam.com/2212/fundamentals/case-structure/controldict/
- Function objects: https://doc.openfoam.com/2306/tools/post-processing/function-objects/
- postProcess: https://doc.openfoam.com/2312/tools/post-processing/utilities/postProcess/
- probes: https://doc.openfoam.com/2312/tools/post-processing/function-objects/sampling/probes/
- case termination / residualControl: https://doc.openfoam.com/2306/tools/processing/numerics/solvers/case-termination/
