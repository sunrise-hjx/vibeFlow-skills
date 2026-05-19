# Scilab Knowledge Base And Practical Tips

Positioning: an engineering numerical computing, control, optimization, signal-processing, and lightweight post-processing scripting backend.

This document only contains software knowledge, key concepts, failure interpretation, and adapter design points. Standard directories, task recipes, and delivery gates remain in the playbook.

## Capability Boundary Notes

- Suitable for matrix calculations, control systems, optimization, signal processing, data cleaning, and report charts.
- `.sce` is suitable for workflow scripts, and `.sci` is suitable for function libraries.
- Not suitable for taking on complex CAE solver responsibilities; it is better used as an analysis, post-processing, or prototyping layer.

## Object And File Model

| Item | Description |
|---|---|
| `.sce` | Batch entry script. |
| `.sci` | Reusable function definition. |
| CSV/MAT/DAT | Data exchange formats. |
| graphics export | Chart output. |
| Xcos | Graphical dynamic-system modeling; it can be an extension but should not be the only automation entry point. |

## Key Concepts And Terms

- Use the CLI for batch processing, with no GUI dependency.
- Matrix dimension checks are more reliable than guessing after errors occur.
- Optimization, control, and signal processing all require recording sampling time or variable units.
- Randomized algorithms must use a fixed seed.
- Manually saving graphics windows is not reproducible.
- Scilab is similar to MATLAB, but functions and toolboxes are not fully compatible.

## Modeling And Solution Judgment

- For post-processing, prefer reading clean CSV files instead of parsing huge solver logs directly.
- Save initial values, bounds, tolerances, and iteration history for optimization.
- Save sampling frequency and window settings for FFT/filtering.
- Save initial values, time step, and solver selection for ODEs.
- Fix chart size, format, and paths.

## Common Failure Modes

| Item | Description |
|---|---|
| Undefined variable/function | The `.sci` file was not executed or the path is wrong. |
| Inconsistent row/column dimensions | Matrix dimensions do not match. |
| Wrong CSV columns | Column names/units are missing or delimiters are inconsistent. |
| Plot not saved | The script depends on the GUI or does not specify an output path. |
| Optimization does not converge | Initial values, scaling, constraints, or the objective function are discontinuous. |

## Adapter / Generator Design Points

- The entry script sets the case root directory, and all paths are relative.
- Function-library interfaces document inputs, outputs, units, and exception conditions.
- Prefer CSV/JSON for data exchange and avoid private text formats.
- Logs record the command, exit code, and error line.
- Tests cover matrices, ODEs, optimization, missing-column data, and headless plotting.

## Official Documentation Entry Points

- [Scilab documentation](https://help.scilab.org/docs/2026.0.1/en_US/index.html)
- [Scilab functions](https://help.scilab.org/docs/2026.0.1/en_US/functions.html)
- [Scilab tutorials](https://www.scilab.org/tutorials)
