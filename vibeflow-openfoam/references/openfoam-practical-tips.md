# OpenFOAM Knowledge Base and Practical Tips

Positioning: a finite-volume CFD and extensible C++ framework backend covering meshes, dictionaries, solvers, functionObjects, UDF libraries, and post-processing.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design notes. Standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundary Quick Notes

- Suitable for mainstream CFD, OpenFOAM tutorial derivation, dictionary configuration, custom solver/library work, and rich post-processing.
- An OpenFOAM case is a directory database, not a single input file.
- Not suitable for direct execution when patches, fields, and dictionaries are inconsistent.

## Object and File Model

| Item | Description |
|---|---|
| `0/0.orig` | Initial fields and boundary fields. |
| `constant` | Properties, turbulence, multiphase setup, mesh, and model libraries. |
| `system` | `controlDict`, `fvSchemes`, `fvSolution`, and mesh/control dictionaries. |
| functionObjects | Runtime evidence such as sampling, forces, residuals, and field averages. |
| `postProcessing` | Function-object output directory. |

## Key Concepts and Terms

- Field-file `boundaryField` entries must cover every patch in the `polyMesh` boundary.
- `fvSchemes` controls discretization schemes, and `fvSolution` controls linear/nonlinear solving.
- Changing turbulence model often requires multiple field files and dictionary changes.
- Region cases separate fields and dictionaries by region.
- functionObjects are central to automated post-processing.
- OpenFOAM C++ extensions integrate through runtime selection tables and the `wmake` system.

## Modeling and Solve Judgement

- First run the closest tutorial skeleton, then replace the physics.
- After mesh changes, run `checkMesh` before looking at solver behavior.
- Locate dictionary syntax errors with `foamDictionary` first.
- Parallel post-processing must account for `processor` directories and `reconstructPar`.
- The first `FOAM FATAL ERROR` in the log is the root-cause entry point.

## Common Failure Modes

| Item | Description |
|---|---|
| Cannot find patchField entry | Field files were not synchronized after patch renaming. |
| keyword not found | Dictionary path or model keyword is missing. |
| floating point exception | Mesh quality, initial condition, boundary, or numerical scheme problem. |
| Unknown patchField type | Library is not loaded or the type is misspelled. |
| Missing postProcessing | functionObject is not enabled or write time has not been reached. |

## Adapter / Generator Design Notes

- Keep tutorial selection and dictionary mapping as separate responsibilities; tips do not replace them.
- Put UDF code under `UDF/src` or `UDF/solver`; cases call it through `libs` and `application`.
- Log parsers should support serial, parallel, `latestTime`, and functionObject outputs.
- Templates should preserve `0.orig`; `Allclean` must not delete sources of truth.
- New keywords must have defaults, dimension notes, error messages, and a minimal case.

## Official Resource Entry Points

- [OpenFOAM documentation](https://doc.openfoam.com/)
- [Case structure](https://doc.openfoam.com/2312/fundamentals/case-structure/)
- [Function objects](https://doc.openfoam.com/2312/tools/post-processing/function-objects/)
