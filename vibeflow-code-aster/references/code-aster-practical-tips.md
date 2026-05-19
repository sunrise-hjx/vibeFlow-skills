# Code_Aster Knowledge Base and Practical Tips

Positioning: an industrial-grade open-source backend for structural FEM, thermo-structural analysis, contact, and modal analysis, centered on Python-style command files and the MED mesh ecosystem.

This document contains only software knowledge, key concepts, failure interpretation, and adapter design points; standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundaries

- Suitable for serious structural, thermo-structural, contact, material-nonlinearity, and auditable `.comm` command-flow workflows.
- Compared with CalculiX, it places more emphasis on command objects, result concepts, and MED groups; template generators should be more structured.
- Not suitable for bare meshes without grouping semantics.

## Object and File Model

| Item | Description |
|---|---|
| `.comm` | Command file containing `DEBUT`, mesh reading, model assignment, material assignment, loads, solve, output, and `FIN`. |
| `.export` | Run description file that declares input/output file roles and resources. |
| MED mesh | Carries `GROUP_MA/GROUP_NO` and is central to boundary and region mapping. |
| `.mess` | The most important log; `<F>` fatal and `<A>` alarm are diagnostic entry points. |
| `.rmed/.resu` | Field results and text results; reports usually need both. |

## Key Concepts and Terms

- `PHENOMENE/MODELISATION` in `AFFE_MODELE` is the key choice that maps physics to the element model.
- `DEFI_MATERIAU` only defines material; it must be assigned to groups through `AFFE_MATERIAU`.
- Code_Aster variables are commonly passed as "concepts", so generators must maintain a dependency graph of concept names.
- MED group names are more important than mesh IDs; automation should preserve physical naming whenever possible.
- `CALC_CHAMP` is a key step for turning solve results into reportable quantities such as stress and reaction force.
- Alarms are not always blocking, but the first fatal error must be handled first.

## Modeling and Solve Judgment

- Ordering `.comm` by semantics is more maintainable than concatenating in `caseDict` field order.
- First validate groups, materials, and loads on a small linear model, then enable contact/nonlinearity.
- Thermo-structural workflows must define the temperature-field source, reference temperature, and thermal-expansion parameters.
- Shell/beam/solid modeling choices must match mesh dimension.
- If a result concept does not exist in `.mess`, the usual cause is an earlier command failure or naming inconsistency.

## Common Failure Modes

| Item | Description |
|---|---|
| `<F>` fatal | Command syntax, concept name, mesh group, or material/load reference error. |
| group missing | MED conversion lost a group, or names in `.comm` are inconsistent. |
| modelisation mismatch | Solid/shell/beam/thermal model does not match the elements. |
| empty results | `IMPR_RESU` was not executed or `CALC_CHAMP` is missing. |
| contact non-convergence | Contact surface, normal direction, load increment, or material-nonlinearity issue. |

## Adapter / Generator Design Points

- Generate `.comm` from an object tree, not a large string template.
- After importing MED, first generate a group inventory for UI display and later mapping.
- The `.mess` parser should output fatal entries, alarms, iterations, result files, and resource usage.
- Split templates by analysis family: static, thermal, modal, contact, and thermo-mechanical.
- Preserve `.export` as the reproducibility entry point instead of recording only the run command.

## Official Resources

- [Code_Aster documentation](https://codeaster.readthedocs.io/)
- [Official documentation index](https://www.code-aster.org/V2/doc/default/en/index.php)
- [Code_Aster source](https://gitlab.com/codeaster/src)
