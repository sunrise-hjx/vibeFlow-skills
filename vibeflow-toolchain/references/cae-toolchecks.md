# VibeCAE Tool Checks

These checks are only for determining whether the currently selected backend is available. Do not require the user to install all backends at once; if a tool is not selected by the current case, its absence can only be recorded as missing optional capability.

General rules:

- Prefer `VIBEFLOW_<TOOL>` or `VIBEFLOW_<TOOL>_*` environment variables to override tool entries.
- Then use common command names in `PATH`.
- Check commands should remain read-only, lightweight, and repeatable.
- For framework-style tools, check the "specific application entry" or "source tree"; do not assume one unified solver command exists.
- Before running a real case, the backend's own input dry-run, syntax check, or minimal benchmark must be performed again.

## Entry Variable Conventions

| Tool | Recommended Environment Variables | Common Entries |
| --- | --- | --- |
| FreeCAD | `VIBEFLOW_FREECADCMD`, `VIBEFLOW_FREECAD` | `FreeCADCmd`, `freecadcmd`, `FreeCAD`, `freecad` |
| Code_Aster | `VIBEFLOW_RUN_ASTER`, `VIBEFLOW_CODE_ASTER` | `run_aster`, `as_run` |
| FEniCS/FEniCSx | `VIBEFLOW_FENICS_PYTHON`, `VIBEFLOW_PYTHON` | Python module: `dolfinx`, legacy `dolfin` |
| MOOSE | `VIBEFLOW_MOOSE_APP`, `VIBEFLOW_MOOSE_ROOT` | `<app>-opt`, `run_tests` |
| LAMMPS | `VIBEFLOW_LAMMPS` | `lmp`, `lmp_mpi`, `lmp_serial` |
| Scilab | `VIBEFLOW_SCILAB` | `scilab-cli`, `scilab-adv-cli`, `scilab` |
| SU2 | `VIBEFLOW_SU2_CFD`, `SU2_RUN` | `SU2_CFD` |
| FDS | `VIBEFLOW_FDS`, `VIBEFLOW_SMOKEVIEW` | `fds`, `smokeview` |
| Elmer | `VIBEFLOW_ELMER_SOLVER`, `VIBEFLOW_ELMER_GRID` | `ElmerSolver`, `ElmerGrid` |
| CalculiX | `VIBEFLOW_CALCULIX_CCX`, `VIBEFLOW_CALCULIX_CGX` | `ccx`, `cgx` |
| FreeFEM | `VIBEFLOW_FREEFEM`, `VIBEFLOW_FREEFEM_MPI` | `FreeFem++`, `FreeFem++-mpi` |
| OpenRadioss | `VIBEFLOW_OPENRADIOSS_STARTER`, `VIBEFLOW_OPENRADIOSS_ENGINE` | `starter_*`, `engine_*` |
| Nektar++ | `VIBEFLOW_NEKTAR_SOLVER` | `IncNavierStokesSolver`, `CompressibleFlowSolver`, `ADRSolver`, `NekMesh`, `FieldConvert` |
| OpenLB | `VIBEFLOW_OPENLB_ROOT`, `VIBEFLOW_OPENLB_EXAMPLE` | source tree + `make` |

## FreeCAD

Purpose: interactive/scripted CAD, STEP/STL/FCStd exchange, and geometry checks.

```bash
FREECAD_CMD="${VIBEFLOW_FREECADCMD:-${VIBEFLOW_FREECAD:-}}"
[ -z "$FREECAD_CMD" ] && FREECAD_CMD="$(command -v FreeCADCmd || command -v freecadcmd || command -v FreeCAD || command -v freecad || true)"

[ -n "$FREECAD_CMD" ] && "$FREECAD_CMD" --get-config ExeVersion
[ -n "$FREECAD_CMD" ] && "$FREECAD_CMD" --dump-config >/tmp/vibeflow-freecad-config.txt
```

If `--get-config` is unavailable, fall back to `--version` or open a minimal Python script. Different distributions do not use exactly the same names for `FreeCADCmd/freecadcmd/FreeCAD/freecad`.

## Code_Aster

Purpose: structural FEM, thermo-structural analysis, multiphysics, and industrial structural analysis.

```bash
RUN_ASTER="${VIBEFLOW_RUN_ASTER:-${VIBEFLOW_CODE_ASTER:-run_aster}}"
command -v "$RUN_ASTER" || true
"$RUN_ASTER" --help
```

Real runs usually use `.export` files or `.py/.comm` command files:

```bash
"$RUN_ASTER" path/to/case.export
"$RUN_ASTER" path/to/case.py
```

Older environments may only have `as_run`, which can be checked as a compatibility entry, but new workflows should prefer `run_aster`.

## FEniCS / FEniCSx

Purpose: Python-driven finite-element PDE modeling, suitable for research PDEs and rapid multiphysics weak-form prototypes.

```bash
PYTHON="${VIBEFLOW_FENICS_PYTHON:-${VIBEFLOW_PYTHON:-python3}}"
"$PYTHON" -c "import dolfinx; print('dolfinx ok', getattr(dolfinx, '__version__', 'unknown'))"
"$PYTHON" -c "import ufl, basix, ffcx; print('fenicsx stack ok')" || true
```

Legacy FEniCS/DOLFIN compatibility:

```bash
"$PYTHON" -c "import dolfin; print('legacy dolfin ok', dolfin.__version__)" || true
```

Only when neither `dolfinx` nor `dolfin` can be imported should the current FEniCS backend be considered unavailable.

## MOOSE

Purpose: MOOSE application ecosystem and multiphysics FEM framework. MOOSE itself is not a single solver; a specific application is usually run.

```bash
MOOSE_APP="${VIBEFLOW_MOOSE_APP:-}"
[ -n "$MOOSE_APP" ] && "$MOOSE_APP" --help
[ -n "$MOOSE_APP" ] && "$MOOSE_APP" --dump >/tmp/vibeflow-moose-syntax.txt || true

MOOSE_ROOT="${VIBEFLOW_MOOSE_ROOT:-}"
[ -n "$MOOSE_ROOT" ] && [ -x "$MOOSE_ROOT/test/run_tests" ] && "$MOOSE_ROOT/test/run_tests" --help
```

The real run form is usually:

```bash
"$MOOSE_APP" -i input.i
```

Without `VIBEFLOW_MOOSE_APP`, only state that the MOOSE application entry is unspecified; do not search for a generic `moose` command.

## LAMMPS

Purpose: molecular dynamics and granular/material simulations.

```bash
LAMMPS="${VIBEFLOW_LAMMPS:-}"
[ -z "$LAMMPS" ] && LAMMPS="$(command -v lmp || command -v lmp_mpi || command -v lmp_serial || true)"

[ -n "$LAMMPS" ] && "$LAMMPS" -h
```

Real run form:

```bash
"$LAMMPS" -in in.file
```

For parallel runs, prefer `-in` instead of shell redirection:

```bash
mpirun -np 4 "$LAMMPS" -in in.file
```

## Scilab

Purpose: numerical scripting, control, signal processing, optimization, and auxiliary computation.

```bash
SCILAB="${VIBEFLOW_SCILAB:-}"
[ -z "$SCILAB" ] && SCILAB="$(command -v scilab-cli || command -v scilab-adv-cli || command -v scilab || true)"

[ -n "$SCILAB" ] && "$SCILAB" -version
[ -n "$SCILAB" ] && "$SCILAB" -nw -e "disp(getversion()); exit" || true
```

Batch scripts usually use:

```bash
"$SCILAB" -nw -f script.sce -quit
```

## SU2

Purpose: aerodynamic CFD, adjoint optimization, and some structural/multiphysics capabilities.

```bash
[ -n "${SU2_RUN:-}" ] && export PATH="$SU2_RUN:$PATH"
SU2_CFD="${VIBEFLOW_SU2_CFD:-SU2_CFD}"

command -v "$SU2_CFD"
"$SU2_CFD" --help || "$SU2_CFD" -h || true
```

When a configuration file exists, a dry-run can be performed:

```bash
"$SU2_CFD" -d config.cfg
```

Real run form:

```bash
"$SU2_CFD" config.cfg
```

## FDS

Purpose: Fire Dynamics Simulator, smoke/heat-release low-speed LES, with Smokeview visualization.

```bash
FDS="${VIBEFLOW_FDS:-fds}"
SMOKEVIEW="${VIBEFLOW_SMOKEVIEW:-smokeview}"

command -v "$FDS"
"$FDS" -help || "$FDS" -h || true
command -v "$SMOKEVIEW" || true
```

Real run form:

```bash
"$FDS" case.fds
mpiexec -np 4 "$FDS" case.fds
```

Visualization entry is usually:

```bash
"$SMOKEVIEW" case.smv
```

## Elmer

Purpose: multiphysics FEM, with common entries including mesh conversion and solver.

```bash
ELMER_SOLVER="${VIBEFLOW_ELMER_SOLVER:-ElmerSolver}"
ELMER_GRID="${VIBEFLOW_ELMER_GRID:-ElmerGrid}"

command -v "$ELMER_SOLVER"
command -v "$ELMER_GRID"
"$ELMER_SOLVER" -h || "$ELMER_SOLVER" --help || true
"$ELMER_GRID" -h || "$ELMER_GRID" --help || true
```

Real runs are usually executed in a directory containing `case.sif` or `ELMERSOLVER_STARTINFO`:

```bash
"$ELMER_SOLVER" case.sif
```

## CalculiX

Purpose: structural FEM with Abaqus-like `.inp` input.

```bash
CCX="${VIBEFLOW_CALCULIX_CCX:-ccx}"
CGX="${VIBEFLOW_CALCULIX_CGX:-cgx}"

command -v "$CCX"
"$CCX" -v || "$CCX" --version || true
command -v "$CGX" || true
```

Real run form, where the input file is `jobname.inp`:

```bash
"$CCX" -i jobname
```

Do not pass the `.inp` suffix to `-i` unless the local version documentation explicitly supports it.

## FreeFEM

Purpose: rapid PDE/FEM scripting, with `.edp` input.

```bash
FREEFEM="${VIBEFLOW_FREEFEM:-FreeFem++}"
command -v "$FREEFEM"
"$FREEFEM" -h || true
```

Headless batch run:

```bash
"$FREEFEM" -nw script.edp
```

If the MPI version exists:

```bash
FREEFEM_MPI="${VIBEFLOW_FREEFEM_MPI:-FreeFem++-mpi}"
command -v "$FREEFEM_MPI" && mpirun -np 4 "$FREEFEM_MPI" -nw script.edp
```

## OpenRadioss

Purpose: explicit dynamics, impact/collision, and nonlinear transient structural analysis.

OpenRadioss is usually split into Starter and Engine. Exact executable names vary greatly with platform, compiler, and distribution, so environment-variable overrides must be allowed.

```bash
STARTER="${VIBEFLOW_OPENRADIOSS_STARTER:-}"
ENGINE="${VIBEFLOW_OPENRADIOSS_ENGINE:-}"

[ -z "$STARTER" ] && STARTER="$(command -v starter_linux64_gf || command -v starter_linux64_gf_sp || command -v starter || true)"
[ -z "$ENGINE" ] && ENGINE="$(command -v engine_linux64_gf || command -v engine_linux64_gf_sp || command -v engine || true)"

[ -n "$STARTER" ] && "$STARTER" -help || true
[ -n "$ENGINE" ] && "$ENGINE" -help || true
```

A real run usually executes Starter first to check/split the model, then Engine to solve. Do not automatically run a real model before confirming input naming and version conventions.

## Nektar++

Purpose: spectral/hp element CFD/PDE; common solvers include `IncNavierStokesSolver`, `CompressibleFlowSolver`, and `ADRSolver`.

```bash
NEKTAR_SOLVER="${VIBEFLOW_NEKTAR_SOLVER:-}"
[ -z "$NEKTAR_SOLVER" ] && NEKTAR_SOLVER="$(command -v IncNavierStokesSolver || command -v CompressibleFlowSolver || command -v ADRSolver || true)"

[ -n "$NEKTAR_SOLVER" ] && "$NEKTAR_SOLVER" -h
command -v NekMesh || true
command -v FieldConvert || true
```

Real run form:

```bash
IncNavierStokesSolver mesh.xml session.xml -v
mpirun -np 4 IncNavierStokesSolver mesh.xml session.xml -v
```

## OpenLB

Purpose: lattice Boltzmann method, usually used as a C++ source tree and example-program build system.

```bash
OPENLB_ROOT="${VIBEFLOW_OPENLB_ROOT:-}"
[ -n "$OPENLB_ROOT" ] && [ -f "$OPENLB_ROOT/Makefile" ] && echo "OpenLB root ok: $OPENLB_ROOT"

make --version
${CXX:-c++} --version
command -v mpic++ || true
```

If the user specifies an example directory, a dry-run build check can be performed:

```bash
OPENLB_EXAMPLE="${VIBEFLOW_OPENLB_EXAMPLE:-}"
[ -n "$OPENLB_EXAMPLE" ] && make -C "$OPENLB_EXAMPLE" -n
```

A real run is usually compiled first in the source root or example directory and then executes the generated example binary. Do not assume a global `openlb` command exists.

## Suggested Fields for `errors.entries`

```text
stage        toolchain
category     environment
backend      <freecad | code_aster | fenicsx | moose | lammps | scilab | su2 | fds | elmer | calculix | freefem | openradioss | nektar | openlb>
severity     warning | error | fatal
blocking     true | false
command      <read-only check command>
message      <key error summary>
fixOptions   <set VIBEFLOW_* env / load module / activate env / install backend / choose alternate backend>
```

## Official Resources

- FreeCAD command line / configuration: https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Start_up_and_Configuration.md
- Code_Aster `run_aster`: https://codeaster.readthedocs.io/en/latest/devguide/run_aster/run_aster.html
- FEniCSx documentation: https://docs.fenicsproject.org/
- MOOSE command line usage: https://mooseframework.inl.gov/application_usage/command_line_usage.html
- LAMMPS run basics and command-line options: https://docs.lammps.org/Run_basics.html
- Scilab command line: https://help.scilab.org/docs/2024.0.0/en_US/scilab.html
- SU2 Linux/MacOS setup and `SU2_CFD`: https://su2code.github.io/docs_v7/SU2-Linux-MacOS/
- FDS/Smokeview manuals: https://pages.nist.gov/fds/manuals.html
- Elmer documentation: https://www.elmerfem.org/blog/documentation/
- CalculiX documentation: https://www.calculix.de/
- FreeFEM documentation: https://doc.freefem.org/
- OpenRadioss running guide: https://openradioss.atlassian.net/wiki/spaces/OPENRADIOSS/pages/19628079
- Nektar++ user guide: https://doc.nektar.info/userguide/latest/
- OpenLB user guide: https://www.openlb.net/user-guide/
