# CalculiX Knowledge Base and Practical Tips

Positioning: a lightweight structural FEM backend suitable for Abaqus-style input, linear-elastic/nonlinear static analysis, thermal stress, modal analysis, buckling, and moderately complex contact.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Its strengths are part-level structural analysis and the Abaqus-like `.inp` ecosystem; it is not an explicit high-speed impact platform.
- `ccx` is the solver, while `cgx` is more oriented toward pre/post-processing; do not mix their responsibilities in VibeCAE.
- It is well suited to automatically generating decks after exporting node sets, element sets, and surface sets from Gmsh/FreeCAD.

## Object and File Model

| Item | Description |
|---|---|
| `job.inp` | Main input deck; `ccx -i job` reads it and produces `job.*` outputs. |
| `*NODE/*ELEMENT` | Mesh entities; ID uniqueness and element type determine the usability of all later sets. |
| `*NSET/*ELSET/*SURFACE` | Stable reference layer for constraints, loads, sections, and contact. |
| `*MATERIAL/*SOLID SECTION` | Material-to-element-region binding; defining a material without assigning a section is effectively useless. |
| `.dat/.frd/.sta/.cvg` | Text results, field results, status, and nonlinear convergence diagnostics, respectively. |

## Key Concepts and Terms

- Solid elements usually constrain only translational DOFs 1-3; shell/beam DOF semantics differ, so solid constraints cannot be reused blindly.
- CalculiX has no built-in unit system; `E`, density, loads, length, and time must use one consistent unit system.
- Fixed-end reaction force is central to structural sanity checks; displacement contours alone are not enough.
- Point loads, sharp corners, and fully fixed edges can create stress singularities, so maximum stress may not be engineering-meaningful.
- In contact problems, surface normals, master/slave surfaces, friction, and load steps are more often root causes than solver tolerances.
- Modal frequencies are highly sensitive to density units; thermal stress is highly sensitive to reference temperature and thermal expansion coefficient.

## Modeling and Solve Judgment

- For linear statics, check reaction-force balance before discussing maximum stress.
- For contact, first run without friction and with low load, then add friction, real loads, and nonlinear materials.
- For thermo-structural workflows, validate the temperature field independently before using temperature as a structural load.
- If `.cvg` repeatedly cuts back to the minimum increment, first check contact, plasticity curves, over-constraint, and mesh distortion.
- `C3D4` can be used for smoke tests, but engineering stress conclusions should preferably use second-order tetrahedra or higher-quality hexahedral/hybrid meshes.

## Common Failure Modes

| Item | Description |
|---|---|
| singular matrix | Rigid-body DOFs, disconnected mesh, unclosed contact, or insufficient constraints. |
| too many increments | Nonlinear step too large, unstable contact, or material-curve problem. |
| zero pivot | Constraint, connection, or element-degeneration issue. |
| no `.frd` | Missing field output, early solve failure, or wrong path. |
| reaction imbalance | Incorrect load units, directions, or set references. |

## Adapter / Generator Design Points

- Before generating the deck, first produce a set/surface summary: name, type, entity count, source, and purpose.
- Material-library fields must include the unit system; do not store bare numbers.
- Split result parsing into three layers: status files determine completion, text files extract scalars, and field files are handed to converters.
- Do not overwrite user-imported `.inp` files; place automatic includes under a generated or case directory.
- The diagnoser classifies errors as input, mesh-set, constraint, material, contact, nonlinear, or output.

## Official Resources

- [CalculiX website](http://www.calculix.de/)
- [CCX manual](http://www.dhondt.de/ccx_2.21.pdf)
- [Input deck format](https://web.mit.edu/calculix_v2.7/CalculiX/ccx_2.7/doc/ccx/node160.html)
