# OpenRadioss Knowledge Base and Practical Tips

Positioning: an explicit-dynamics backend suitable for impact, crash, drop, large deformation, contact, material failure, and quasi-static explicit analysis.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design notes. Standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundary Quick Notes

- Suitable for high-speed transient and strong-contact problems.
- Starter checks the model; Engine advances time. The two deck responsibilities must be separated.
- Not suitable for black-box runs that ignore energy balance, time step, and mass scaling.

## Object and File Model

| Item | Description |
|---|---|
| Starter deck `_0000.rad` | Nodes, elements, parts, properties, materials, contacts, and BCs. |
| Engine deck `_0001.rad` | Termination time, time step, outputs, and restart. |
| LAW material | Material constitutive model. |
| INTER/contact | Contact interface. |
| TH/animation/energy | Time-history, animation, and energy outputs. |

## Key Concepts and Terms

- Explicit stable time step is controlled by the smallest element size and material wave speed.
- Mass scaling can accelerate quasi-static runs but changes the dynamic response.
- Hourglass energy and contact energy are important explicit quality indicators.
- Starter success does not mean Engine physical stability.
- Negative volume usually comes from mesh distortion, material, contact, or time-step problems.
- Quasi-static explicit analysis must inspect the kinetic-energy/internal-energy ratio.

## Modeling and Solve Judgement

- Validate material LAW on a single element or small coupon before the full model.
- Start with frictionless or simplified contact, then add realistic friction and failure.
- Energy balance is more important than the final animation.
- Output frequency must capture impact peaks.
- Mass-scaling ratio and impact must be recorded.

## Common Failure Modes

| Item | Description |
|---|---|
| Starter fatal | ID, include, part/property/material reference error. |
| Engine stop | Negative volume, time step collapse, or contact instability. |
| Large energy error | Hourglass, contact, material, or mass-scaling problem. |
| Time-step collapse | Small elements, stiff materials, or distortion. |
| Missing TH | Required output request was not defined. |

## Adapter / Generator Design Notes

- The ID manager should allocate node, element, part, property, material, set, and interface spaces.
- Material libraries should store LAW, units, curves, strain-rate range, and failure range.
- Log parsers should extract Starter fatal errors, Engine stops, energy, and minimum dt.
- Result converters should convert TH to CSV and animation files to visualization formats.
- Template tests should include single-element tension, contact compression block, drop test, and quasi-static explicit cases.

## Official Resource Entry Points

- [OpenRadioss documentation](https://openradioss.atlassian.net/wiki/spaces/OPENRADIOSS/)
- [OpenRadioss GitHub](https://github.com/OpenRadioss/OpenRadioss)
- [OpenRadioss examples](https://github.com/OpenRadioss/Examples)
