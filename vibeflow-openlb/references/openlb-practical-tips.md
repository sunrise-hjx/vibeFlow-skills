# OpenLB Knowledge Base and Practical Tips

Positioning: a C++ lattice Boltzmann backend focused on conversion from physical quantities to lattice units, material numbers, and templated source code.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design notes. Standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundary Quick Notes

- Suitable for LBM flow, heat transfer, porous media, and voxelized-geometry studies.
- Usually derived from OpenLB examples as a C++ application rather than generated as a single configuration file.
- Not suitable as a black-box conventional CFD tool that ignores Mach number, tau, and resolution.

## Object and File Model

| Item | Description |
|---|---|
| `UnitConverter` | Bridge between physical units and lattice units. |
| `SuperGeometry` / material number | Geometry regions and boundary semantics. |
| Dynamics/descriptor | Model choices such as D2Q9, D3Q19, BGK, MRT, or thermal descriptors. |
| `prepareGeometry` / `prepareLattice` | Common organization functions in OpenLB cases. |
| VTK/VTI/statistics | Field outputs and scalar monitoring. |

## Key Concepts and Terms

- LBM stability is strongly affected by Mach number, relaxation time, resolution, and boundary settings.
- The material number is the core ID for inlet, outlet, wall, fluid, and obstacle regions.
- Lattice units must not be reported directly as SI quantities.
- OpenLB API changes across versions can affect templates.
- Complex STL/indicator geometry has voxelization error.
- Serial material distribution should be validated before parallel execution.

## Modeling and Solve Judgement

- Validate `UnitConverter` and boundaries first with channel flow or cavity flow.
- If Mach number is too high or tau is close to its limit, recompute lattice parameters first.
- Convert scalar outputs such as force, flow rate, and pressure drop back to physical units.
- Geometry details smaller than the lattice resolution are unreliable.
- Ensure boundaries and stability are correct before performance optimization.

## Common Failure Modes

| Item | Description |
|---|---|
| Compile failure | OpenLB version/API or Makefile environment problem. |
| NaN/unstable | Mach number, tau, inlet velocity, initial condition, or boundary problem. |
| Invalid boundary | Material number assignment is empty or wrong. |
| VTK lacks target field | Writer was not registered, or output interval was not reached. |
| Inconsistent parallel result | Cuboid/load balancer or halo setup issue. |

## Adapter / Generator Design Notes

- Case templates should keep the typical OpenLB function structure.
- `UnitConverter` output should be written into a manifest.
- Geometry importers should output a material-number statistics table.
- Post-processors should convert lattice time, velocity, and force back to physical units.
- Test sets should include Poiseuille, cavity, cylinder, and STL-geometry cases.

## Official Resource Entry Points

- [OpenLB documentation](https://www.openlb.net/documentation/)
- [OpenLB user guide PDF](https://www.openlb.net/wp-content/uploads/2023/06/olb-ug-1.6r0.pdf)
- [OpenLB examples](https://www.openlb.net/examples/)
