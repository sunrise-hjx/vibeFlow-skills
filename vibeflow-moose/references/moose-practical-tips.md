# MOOSE Knowledge Base and Practical Tips

Positioning: an application-development-oriented multiphysics FEM framework whose core is an input-file object system, Kernel/Material/BC/Executioner, and extensible C++ applications.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for long-maintained multiphysics applications, material models, phase field, thermo-mechanical coupling, reaction-diffusion, and custom PDEs.
- MOOSE is a framework, not one fixed solver; you must know which objects the current application registers.
- Not suitable for blindly writing input files without understanding the app/module.

## Object and File Model

| Item | Description |
|---|---|
| `case.i` | MOOSE input file. |
| `Variables/Kernels` | Unknowns and residual terms. |
| `Materials` | Property producers consumed by Kernels/BCs/AuxKernels. |
| `Executioner` | Steady/transient and nonlinear/linear solve controls. |
| `Outputs/Postprocessors` | Exodus/CSV output and report scalars. |

## Key Concepts and Terms

- Input files use block-hierarchical syntax, with rules for strings, arrays, and brace expressions.
- Kernels consume variables and material properties; Material property names must match.
- Actions can automatically generate groups of objects, but they hide details; expand and understand them when debugging.
- MultiApps/Transfers are the core of multi-application coupling.
- Postprocessors are the entry points for report metrics; do not rely only on Exodus fields.
- New Kernels usually implement residual/Jacobian.

## Modeling and Solve Judgment

- First confirm the app executable and available objects.
- For nonlinear failure, inspect variable ranges, material properties, and boundaries before preconditioners.
- In transient runs, record dt, end_time, output interval, and adaptivity separately.
- For multiphysics, split into single-physics tests first, then connect Transfers.
- Each parameter-sweep run should have its own output directory.

## Common Failure Modes

| Item | Description |
|---|---|
| Object not registered | The current app/module does not have this Kernel/Material/BC. |
| Material property not found | Name or block-scope error. |
| Nonlinear solve did not converge | Initial value, scale, material, BC, or Jacobian issue. |
| Boundary not found | Mesh boundary name/ID mismatch. |
| Exodus has no variables | Outputs or variable/aux settings are missing. |

## Adapter / Generator Design Points

- The generator queries/configures app capabilities before writing inputs.
- The object graph maintains Variables -> Kernels -> Materials -> BCs -> Outputs.
- New C++ objects must include a minimal input test.
- The log parser distinguishes missing object, missing property, and convergence failure.
- The template library is layered by module/application; do not make one universal `.i`.

## Official Resources

- [MOOSE Framework](https://mooseframework.inl.gov/)
- [Input file syntax](https://mooseframework.inl.gov/application_usage/input_syntax.html)
- [Examples and tutorials](https://mooseframework.inl.gov/getting_started/examples_and_tutorials/index.html)
