# Environment Checks

## Stage-to-Tool Mapping

| Stage | Required Tools | Optional/Common Tools |
| --- | --- | --- |
| caseDict | Text editing, optional syntax check with `foamDictionary` | Python helper validation |
| geometry | Python with CadQuery/OCP, or external CAD files | `ocp_tessellate`, STEP/STL check tools |
| mesh | The actual route among `blockMesh`/`gmsh`/`snappyHexMesh` | `surfaceFeatureExtract`, `gmshToFoam`, `createPatch`, `topoSet` |
| run | OpenFOAM bashrc, target solver, `foamDictionary`, `checkMesh` | `decomposePar`, `reconstructPar`, `postProcess` |
| postprocess | Python or `pvpython` | pandas/matplotlib/numpy, ParaView GUI |
| report | Text/Markdown, optional Python | pandoc/LaTeX optional; should not block an md report |
| vibecae-backend | Backend tool selected by the current case | FreeCAD, Code_Aster, FEniCS/FEniCSx, MOOSE, LAMMPS, Scilab, SU2, FDS, Elmer, CalculiX, FreeFEM, OpenRadioss, Nektar++, OpenLB |

VibeCAE backends are not all mandatory installations. Treat a backend as a blocking check only when it is explicitly selected by the current `caseDict`, user task, or workflow stage. See `cae-toolchecks.md` for detailed commands.

## General Environment Entries

OpenFOAM:

```bash
# If the current shell has already loaded OpenFOAM, the following commands should be directly available.
command -v foamDictionary
command -v checkMesh

# If it has not been loaded yet, prefer environment variables provided by the user or launcher.
[ -n "${VIBEFLOW_OPENFOAM_BASHRC:-}" ] && source "$VIBEFLOW_OPENFOAM_BASHRC"

# If still unavailable, ask the user for the local OpenFOAM bashrc, or load a module, package-manager environment, or container according to the local installation method.
# Do not hard-code one machine's OpenFOAM installation prefix in a general skill.
```

Python helper / CadQuery / Gmsh environment:

```bash
# Prefer the explicitly provided Python interpreter.
PYTHON="${VIBEFLOW_PYTHON:-python3}"

# If the project provides a virtual-environment path, activate it.
[ -n "${VIBEFLOW_PYTHON_ENV:-}" ] && [ -f "$VIBEFLOW_PYTHON_ENV/bin/activate" ] && source "$VIBEFLOW_PYTHON_ENV/bin/activate"

"${PYTHON}" --version
```

ParaView:

```bash
PVPYTHON="${VIBEFLOW_PVPYTHON:-pvpython}"
if ! { [ -x "$PVPYTHON" ] || command -v "$PVPYTHON" >/dev/null 2>&1; }; then
  PVPYTHON="$(command -v pvpython3 || command -v pvpython || true)"
fi
[ -n "$PVPYTHON" ] && "${PVPYTHON}" --version
```

## Recommended Check Commands

### Python

```bash
PYTHON="${VIBEFLOW_PYTHON:-python3}"
"${PYTHON}" --version
command -v "${PYTHON}" || true
```

### CadQuery Geometry

```bash
[ -n "${VIBEFLOW_PYTHON_ENV:-}" ] && [ -f "$VIBEFLOW_PYTHON_ENV/bin/activate" ] && source "$VIBEFLOW_PYTHON_ENV/bin/activate"
PYTHON="${VIBEFLOW_PYTHON:-python3}"

"${PYTHON}" -c "import cadquery as cq; print(cq.__version__)"
"${PYTHON}" -c "import ocp_tessellate; print('ocp_tessellate ok')" || true

# If vibeflow_geo is installed as a Python module, prefer the module entry; otherwise fall back to the resource directory.
if "${PYTHON}" -c "import vibeflow_geo.runner" >/dev/null 2>&1; then
  "${PYTHON}" -m vibeflow_geo.runner \
    --case "$PWD" --script "A-geo/geometry.py" --mode preview --output "A-geo/preview/scene.json"
elif [ -n "${VIBEFLOW_RESOURCE_DIR:-}" ] && [ -f "$VIBEFLOW_RESOURCE_DIR/python/vibeflow_geo/runner.py" ]; then
  "${PYTHON}" "$VIBEFLOW_RESOURCE_DIR/python/vibeflow_geo/runner.py" \
    --case "$PWD" --script "A-geo/geometry.py" --mode preview --output "A-geo/preview/scene.json"
else
  echo "vibeflow_geo runner not found; set VIBEFLOW_RESOURCE_DIR or install vibeflow_geo in the active Python environment."
fi
```

### Gmsh Python

```bash
[ -n "${VIBEFLOW_PYTHON_ENV:-}" ] && [ -f "$VIBEFLOW_PYTHON_ENV/bin/activate" ] && source "$VIBEFLOW_PYTHON_ENV/bin/activate"
PYTHON="${VIBEFLOW_PYTHON:-python3}"
"${PYTHON}" -c "import gmsh; gmsh.initialize(); print(gmsh.__version__); gmsh.finalize()"
```

### Gmsh

```bash
GMSH="${VIBEFLOW_GMSH:-gmsh}"
"${GMSH}" --version

[ -n "${VIBEFLOW_PYTHON_ENV:-}" ] && [ -f "$VIBEFLOW_PYTHON_ENV/bin/activate" ] && source "$VIBEFLOW_PYTHON_ENV/bin/activate"
PYTHON="${VIBEFLOW_PYTHON:-python3}"
"${PYTHON}" -c "import gmsh; gmsh.initialize(); print(gmsh.__version__); gmsh.finalize()"
```

### OpenFOAM

```bash
[ -n "${VIBEFLOW_OPENFOAM_BASHRC:-}" ] && source "$VIBEFLOW_OPENFOAM_BASHRC"
foamDictionary -help
checkMesh -help
postProcess -help
simpleFoam -help
```

The target solver should be replaced by the backend application derived from `physicalProblem`, `numericalMethod`, and `execution`; after an OpenFOAM case is generated, it may also be read from `application` in `system/controlDict`.

### ParaView

```bash
PVPYTHON="${VIBEFLOW_PVPYTHON:-pvpython}"
if ! { [ -x "$PVPYTHON" ] || command -v "$PVPYTHON" >/dev/null 2>&1; }; then
  PVPYTHON="$(command -v pvpython3 || command -v pvpython || true)"
fi
[ -n "$PVPYTHON" ] && "${PVPYTHON}" --version
[ -n "$PVPYTHON" ] && "${PVPYTHON}" -c "from paraview.simple import *; print('paraview.simple ok')"
```

## Failure Classification

### Tool Missing

Symptoms:

- `command not found`
- `No such file or directory`
- `ModuleNotFoundError`

Handling:

- State exactly what is missing and which stage it affects.
- Provide minimal fix suggestions or alternate routes.
- Write to `errors.entries`, set `category=environment`, and set `blocking true` if blocking.

### Environment Not Loaded

Symptoms:

- OpenFOAM commands are not found, but bashrc exists.
- Python `gmsh` can be imported in a venv but not in system Python.
- `pvpython` is not in PATH, but an absolute path works.

Handling:

- Explain that `source` is needed or that an explicit tool entry should be used.
- Do not write temporary shell state into `caseDict`.
- If changing `.bashrc`, global environment variables, or installing packages is needed, request confirmation first.

### Tool Runs but Case Fails

Symptoms:

- Command is executable, but a CadQuery script Boolean fails.
- Gmsh runs, but physical groups are missing.
- `checkMesh` runs, but mesh quality is fatal.
- Solver starts but diverges.

Handling:

- This is not a toolchain issue; hand off to `vibeflow-geometry`, `vibeflow-mesh`, `vibeflow-openfoam`, or `vibeflow-postprocess`.

## Availability Conclusion Template

```text
Stage:
Check item:
Result:
Impact scope:
Conclusion: toolchain issue / case issue / needs further separation
Next step:
```

## Suggested `errors` Fields

```text
stage        toolchain
category     environment
severity     warning | error | fatal
status       open | investigating | fixed | verified
blocking     true | false
detectedBy   codex
command      <check command>
message      <key error summary>
fixOptions   <source bashrc / activate venv / install package / use alternate tool>
verifiedBy   <successful check command>
```

## Official Resources

- OpenFOAM command line: https://doc.openfoam.com/2312/fundamentals/command-line/
- OpenFOAM mesh conversion: https://doc.openfoam.com/2312/tools/pre-processing/mesh/conversion/
- Gmsh manual: https://gmsh.info/doc/texinfo/
- CadQuery documentation: https://cadquery.readthedocs.io/en/latest/index.html
- ParaView Python: https://www.paraview.org/paraview-docs/nightly/python/
