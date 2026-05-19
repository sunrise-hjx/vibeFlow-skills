# Mesh Strategy

## Mesher Selection Matrix

| Condition | Preferred Route | Notes |
| --- | --- | --- |
| Regular box, channel, cavity, 2D extrusion | `blockMesh` | Most controllable, suitable for tutorial benchmarks and background meshes |
| Clear STEP/CAD semantics and physical groups required | `gmsh` | Suitable for CadQuery/OpenCascade geometry |
| Complex STL surface, external-flow body fitting, native OpenFOAM workflow | `snappyHexMesh` | Stabilize castellated/snap first, then add layers |
| Regular background domain plus complex object | `hybrid` | Commonly `blockMesh + snappyHexMesh` |
| External mesh already exists | `importedMesh` | Focus on scale, patches, element types, and conversion |

Do not choose snappyHexMesh solely because the geometry is complex. If the geometry comes from STEP and patch/volume naming matters, Gmsh is often more direct.

## Mapping `caseDict.mesh` Fields to Actions

- `meshSource`: decides whether the mesh comes from `generated`, `imported`, `solverNative`, or `external`.
- `meshIntent`: determines quality and cost, commonly `smoke/coarse/production/validation/meshIndependence`.
- `dimension`: determines 1D/2D/3D meshing and front/back, shell, beam, or similar handling.
- `topology`: determines `structured`, `unstructured`, `hybrid`, `overset`, `conformal`, or `nonConformal`.
- `elementFamilies`: determines element families such as line/tri/quad/tet/hex/prism/poly/shell/beam.
- `targetCellOrElementCount`: constrains overall scale.
- `characteristicSize/minSize/maxSize/growthRate`: controls global size and size transitions.
- `boundaryLayerRequired`: determines whether near-wall layers, prism layers, or equivalent boundary-layer treatment are needed.
- `adaptivity`: determines whether h/p/hp/dynamic/goalOriented adaptivity is needed.
- `qualityTargets`: quality gates such as skewness, non-orthogonality, Jacobian, aspect ratio, and minimum volume.
- `artifacts`: meshing scripts, mesh files, converted mesh, quality reports, and boundary reports.

Naming sources should no longer be expressed as a separate OpenFOAM `patchMap`; instead, derive them jointly from `geometry.entities`, `regions`, `interfaces`, and `boundariesLoadsInitials.boundarySets`.

## blockMesh Strategy

Applies to:

- Simple regular domains, 2D/quasi-2D cases, wedges, pipes, cavities, and background meshes.

Must be explicit:

- `caseMeta.units.length`, `geometry.scaleToMeters`, and the mesh scale required by the target backend
- vertices, blocks, cellCounts, grading
- Boundary patch names, and `empty` front/back patches in 2D
- Wedge angle, mergePairs, periodic/symmetry patches

Common risks:

- `empty` patches are not parallel or the number of cells through thickness is wrong.
- Grading direction is inconsistent with the main flow direction.
- Patch/physical group/zone names are inconsistent with `boundariesLoadsInitials.boundarySets`, `regions`, or `interfaces`.

## Gmsh Strategy

Applies to:

- STEP/CAD-driven workflows, explicit physical surfaces/volumes, local size fields, boundary layers, tetrahedral/prism/2D meshes.

Key rules:

- Physical groups must be explicitly defined and named, aligned with OpenFOAM patches/regions.
- When physical groups are defined, exported meshes usually keep only elements belonging to physical groups; omissions can cause boundary loss.
- `Mesh.MeshSizeMin/Max` must be coordinated with Distance/Threshold/BoundaryLayer fields.
- Boundary layers must specify `firstLayerHeight`, `growthRate`, `nLayers`, or total thickness.
- When OpenFOAM conversion is needed, first test `gmshToFoam` compatibility with the current msh format; use msh2 when necessary.

Recommended outputs:

- `B-mesh/build_mesh.py` or `B-mesh/*.geo`
- `B-mesh/*.msh`
- `B-mesh/mesh_manifest.json`
- `B-mesh/boundary_report.md`

## snappyHexMesh Strategy

Applies to:

- STL/triSurface body-fitted workflows, complex external flows, and native OpenFOAM castellated/snap/layers pipelines.

Key rules:

- `constant/triSurface/*.stl` filenames must match patch targets.
- `locationInMesh` must be inside the fluid region, avoiding solids or boundaries.
- Run castellated + snap first, then add layers after that is stable.
- Consider `surfaceFeatureExtract`, `featureAngle`, and `explicitFeatureSnap` together with sharp edges.
- Do not silently reduce the layer count when layers fail; if a fallback is enabled, record it in `errors`.

## Boundary Layers and y+

If `physicalProblem.governingModels.fluid.turbulence` and near-wall treatment require wall functions, a common target `y+` range is 30-300; for wall-resolved/low-Re treatment, the target is usually close to 1. The actual threshold should be determined from the user objective, model, and backend reference.

First-layer height requires fluid properties, reference velocity, and a wall-shear estimate. When information is insufficient:

- Record `targetYPlus` and wall treatment first.
- A rough estimate may be used for the initial mesh, but mark it as `source assumption`.
- During post-processing, it must be verified with the `yPlus` function object.

## Local Refinement Suggestions

- External-flow bluff bodies: body surface, near-wall region, wake box, upstream/downstream domain boundaries.
- Internal flow: inlet development length, elbows, contraction/expansion sections, nozzles, mixing zones, wall heat-flux regions.
- Free surfaces: initial interface, wave surface, splash region.
- Rotating machinery: blade leading/trailing edges, tip clearance, rotor-stator interface.
- Multi-region heat transfer: fluid-solid interface, thin walls, and regions near heat sources.

## OpenFOAM Conversion Concerns

- Patch names are not lost and are not converted into a default patch.
- Mesh scale is correct, avoiding mm/m mistakes.
- Cell types are compatible with the target solver and fvSchemes.
- Run `createPatch`, `changeDictionary`, `topoSet`, or `renumberMesh` when necessary.
- After conversion, `checkMesh` must be run, and the log should be written to `mesh.artifacts.qualityReport` or `execution.logs`.

## Minimal Quality-Check Set

- Whether cell/element count is close to `mesh.targetCellOrElementCount` and satisfies the current `mesh.meshIntent`.
- Whether patch/physical group/zone lists are consistent with `boundariesLoadsInitials.boundarySets`, `regions`, and `interfaces`.
- Non-orthogonality.
- Internal/boundary skewness.
- Determinant, tet quality, minimum volume, and face area.
- Aspect ratio, concave cells, face weight, and twist.
- Boundary-layer count, first-layer height, and y+ target.
- Whether multi-region interface patches and cellZone/faceZone definitions are complete.

## Failure Classification

- Geometry issue: non-watertight geometry, self-intersection, scale, or missing patch source.
- Size-field issue: local size conflicts, excessive growth rate, or insufficient gap cells.
- Boundary-layer issue: first layer too thick/thin, layer collision, or failure near sharp edges.
- Naming issue: physical groups/STL patches/blockMesh boundaries are inconsistent with `caseDict`.
- Conversion issue: format, scale, zone, or polyMesh generation failed.
- Quality issue: `checkMesh` fatal error or exceeded `mesh.qualityTargets`.
- Toolchain issue: gmsh/checkMesh/gmshToFoam unavailable.

## Official Resources

- Gmsh manual: https://gmsh.info/doc/texinfo/
- Gmsh development manual: https://gmsh.info/dev/doc/texinfo/gmsh.html
- OpenFOAM mesh conversion: https://doc.openfoam.com/2312/tools/pre-processing/mesh/conversion/
- OpenFOAM case structure: https://doc.openfoam.com/2212/fundamentals/case-structure/
