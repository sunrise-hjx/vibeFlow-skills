# FDS Knowledge Base and Practical Tips

Positioning: a backend for fire dynamics, smoke, ventilation, heat release, and thermal-hazard simulation, with namelist-style `.fds` input.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for building/compartment fire, smoke, heat release rate, ventilation, sprinklers, and thermal-hazard assessment.
- Real FDS evidence usually comes from CSV time series and `.out`; Smokeview is more visualization-oriented.
- Not suitable for "visual effect only" scenes without fire-source, material, ventilation, and mesh-scale basis.

## Object and File Model

| Item | Description |
|---|---|
| `&MESH` | Computational mesh block that determines resolution and parallel partitioning. |
| `&OBST/&VENT/&HOLE` | Obstruction, opening, and hole geometry. |
| `&REAC/&SURF/&MATL` | Combustion, surface, and material models. |
| `&DEVC/&SLCF/&BNDF` | Device curves, slices, and boundary outputs. |
| `*_hrr.csv/*_devc.csv/.smv/.out` | HRR, device data, Smokeview entry point, and main log. |

## Key Concepts and Terms

- Each FDS input namelist ends with `/`; syntax errors often come from missing terminators or ID references.
- Fire-source area, HRRPUA, growth curves, and fuel models must be interpreted consistently.
- MESH scale affects LES quality; fire-source-related problems should record the characteristic fire diameter or mesh-scale basis.
- VENT can represent either an opening or a boundary condition; its semantics depend on SURF/boundary settings.
- DEVC is the primary entry point for report curves; SLCF/BNDF are better suited to field interpretation.
- Smokeview `.smv` is not numerical validation.

## Modeling and Solve Judgment

- First run a short smoke test to verify geometry, namelists, and outputs, then run the long-duration fire process.
- Fire source, materials, and ventilation must be checked as a coupled set.
- Multi-MESH cases need checks for block-boundary alignment and MPI partitioning.
- Output-frequency control is more important than deleting files afterward.
- Reported fire-source conclusions must read `_hrr.csv`; do not rely only on flame screenshots.

## Common Failure Modes

| Item | Description |
|---|---|
| ERROR in namelist | Missing `/`, comma/quote error, or nonexistent ID reference. |
| mesh overlap/gap | `XB` values of multiple MESH blocks are not aligned. |
| early stop | CFL, numerical divergence, or abnormal combustion/ventilation settings. |
| no CSV | Missing DEVC/HRR output or run has not reached output time. |
| Smokeview opens but metrics are missing | Visualization output exists, but device/HRR numerical evidence is absent. |

## Adapter / Generator Design Points

- Scene generators should maintain an ID registry to prevent SURF/MATL/VENT/DEVC references to nonexistent objects.
- CSV parsers should read units, column names, and the time column, not fixed column numbers.
- Fire-source libraries should store HRR curves, fuel, soot/CO parameters, and sources.
- Automatically check `.out` for ERROR/WARNING, CFL, mesh, and early-stop information.
- Output strategy should be driven by target metrics to avoid generating excessive slice/boundary files.

## Official Resources

- [FDS and Smokeview manuals](https://pages.nist.gov/fds-smv/manuals.html)
- [FDS User Guide](https://github.com/firemodels/fds/releases/download/FDS-6.10.1/FDS_User_Guide.pdf)
- [FDS Technical Reference Guide](https://github.com/firemodels/fds/releases/download/FDS-6.10.1/FDS_Technical_Reference_Guide.pdf)
