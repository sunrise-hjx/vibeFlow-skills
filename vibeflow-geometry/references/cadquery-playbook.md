# CadQuery Geometry Playbook

## Script Shape

Treat `A-geo/geometry.py` as a small, repeatable parametric script. Prefer these entry points:

```python
def build_geometry(ctx):
    body = make_body(ctx.params)
    ctx.stage("01 body", body, color="#2563eb")
    return {"body": body}

def export_geometry(ctx, objects):
    ...
```

`ctx.case_root`, `ctx.a_geo_dir`, `ctx.params`, and `ctx.domain` are provided by Studio's geometry runner. Avoid depending on the shell's current working directory.

## Naming

- Use stable dictionary keys such as `body`, `domain`, `inletBox`, or `refinementRegion`.
- Names need to stay consistent with `geometry.entities`, `regions`, `interfaces`, `boundariesLoadsInitials.boundarySets`, and downstream mesh settings.
- Use `ctx.stage(...)` to expose meaningful construction steps in Geometry Preview.

## Export

- Write generated files to `A-geo/exports/`.
- Prefer `STEP` for CAD exchange, and prefer `STL` for surface-mesh workflows.
- Write `A-geo/geometry_manifest.json`, recording artifact paths, generator, parameter values, and validation notes.

## Validation

Check at least:

- Files exist and have nonzero size.
- Expected bounding box and scale.
- Required region/interface/boundary-set names.
- Before handing off to the meshing stage, check obvious risks from open surfaces, non-manifold geometry, or tiny features.
