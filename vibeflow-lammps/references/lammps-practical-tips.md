# LAMMPS Knowledge Base and Practical Tips

Positioning: a molecular-dynamics and particle/atomistic simulation backend whose core is an input script executed in sequence, potentials, ensembles, and trajectory/thermo output.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for atomic/molecular systems, material micromechanics, diffusion, heat transport, granular systems, and coarse-grained models.
- LAMMPS scripts take effect line by line, and command order itself is part of the model.
- Not suitable for directly applying continuum CAE parameters; potentials and unit systems must be defined first.

## Object and File Model

| Item | Description |
|---|---|
| `units` | Controls all dimensions. |
| `atom_style` | Determines data-file and topology fields. |
| `pair_style/pair_coeff` | Interaction model and potential files. |
| `fix/compute/dump` | Integration, constraints, statistics, and trajectory output. |
| `log.lammps/dump/restart` | Thermo output, trajectories, and restarts. |

## Key Concepts and Terms

- Input scripts are not parsed once in advance; commands execute as they are read.
- Some commands must be used after atoms/box/group definitions.
- Integration fixes such as `fix nve/nvt/npt` must not advance the same group redundantly.
- Element order and unit system in potential files must be checked.
- `thermo_style` is the entry point for diagnosing energy drift and temperature/pressure anomalies.
- `-skiprun` can be used to skip run/minimize while checking script syntax.

## Modeling and Solve Judgment

- Minimize or soft-start first to avoid lost atoms caused by initial overlap.
- For NPT equilibration, inspect the mean and fluctuations, not the final instantaneous pressure alone.
- Tensile/shear simulations must record strain rate; MD strain rates are usually much higher than experiments.
- Dump frequency is determined by post-processing needs and must not be infinitely dense.
- For lost atoms, first check time step, potential, boundaries, initial structure, and external forces.

## Common Failure Modes

| Item | Description |
|---|---|
| ERROR on proc | Script, potential, communication, or local numerical error. |
| Lost atoms | Time step too large, initial overlap, boundary/external-force issue. |
| NaN thermo | Inapplicable potential, overlap, or overly aggressive thermostat/barostat. |
| Incorrect args | Command format or style/package mismatch. |
| No fixes with time integration | No integration fix applied to the target atom group. |

## Adapter / Generator Design Points

- Script generation is split into initialize, system definition, force field, settings, and run/output sections.
- The potential library stores units, elements, sources, applicability, and file hashes.
- The log parser extracts thermo tables, WARNING/ERROR lines, loop time, and lost atoms.
- The trajectory parser supports streaming and sampling to avoid exhausting memory on large dumps.
- The test set includes LJ, EAM metals, molecular data, restarts, and failure examples.

## Official Resources

- [LAMMPS documentation](https://docs.lammps.org/)
- [Input script structure](https://docs.lammps.org/Commands_input.html)
- [Run basics](https://docs.lammps.org/Run_basics.html)
