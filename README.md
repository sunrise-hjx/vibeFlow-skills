# vibeFlow-skills

**vibeFlow-skills** 是 VibeFlow / VibeCAE 智能体系统的技能库，为 Agent 提供结构化的领域知识，覆盖主流开源 CAE 工具链的完整工作流——从需求定义、参数化几何、网格生成、求解器运行，到后处理与报告生成。

每个 skill 由一个 `SKILL.md` 主文件和若干 `references/` 参考文档构成，供智能体在执行对应阶段任务时按需加载。

---

## 目录结构

```
vibeFlow-skills/
├── README.md
├── vibeflow-case-dict/        # 工作流核心：caseDict 参数定义与阶段推进
├── vibeflow-toolchain/        # 环境与工具链诊断
├── vibeflow-geometry/         # CadQuery 参数化几何建模
├── vibeflow-freecad/          # FreeCAD 几何建模与 CAD 交换
├── vibeflow-mesh/             # 网格生成策略（blockMesh / Gmsh / snappyHexMesh）
├── vibeflow-openfoam/         # OpenFOAM CFD 求解与 UDF 开发
├── vibeflow-su2/              # SU2 气动分析与伴随优化
├── vibeflow-openlb/           # OpenLB 格子 Boltzmann 方法
├── vibeflow-nektar/           # Nektar++ 高阶谱元法 CFD/PDE
├── vibeflow-fds/              # FDS 火灾动力学与烟气扩散
├── vibeflow-calculix/         # CalculiX 结构有限元
├── vibeflow-code-aster/       # Code_Aster 结构 FEM 与多物理场
├── vibeflow-elmer/            # Elmer 多物理场有限元
├── vibeflow-moose/            # MOOSE 多物理场应用框架
├── vibeflow-openradioss/      # OpenRadioss 显式动力学（冲击/碰撞）
├── vibeflow-fenics/           # FEniCS/FEniCSx Python 驱动 FEM/PDE
├── vibeflow-freefem/          # FreeFEM 脚本式 FEM 原型验证
├── vibeflow-lammps/           # LAMMPS 分子动力学与粒子模拟
├── vibeflow-scilab/           # Scilab 数值计算与工程脚本
├── vibeflow-postprocess/      # 后处理：Python 图表 + ParaView 可视化
└── vibeflow-report/           # 报告生成
```

---

## Skills 一览

### 工作流骨干

| Skill | 用途 |
|---|---|
| `vibeflow-case-dict` | `0-caseDict/caseDict` 的创建、补全、校验与阶段推进控制。所有阶段的唯一参数来源，负责将用户意图映射到求解器无关的物理/数值问题定义。 |
| `vibeflow-toolchain` | 工具链与环境诊断。区分"环境故障"与"case 定义故障"，检查 OpenFOAM、Python、CadQuery、Gmsh、ParaView、FreeCAD、Code_Aster、FEniCS、MOOSE、LAMMPS、Scilab、SU2、FDS、Elmer、CalculiX、FreeFEM、OpenRadioss、Nektar++、OpenLB 等工具的可用性。 |

### 几何建模

| Skill | 用途 |
|---|---|
| `vibeflow-geometry` | 基于 CadQuery/OCP 的参数化几何建模，从 `caseDict.geometry` 生成可重复、可导出的网格就绪几何体，管理命名面/区域/界面，导出 STEP/STL，完成几何到网格的交接。 |
| `vibeflow-freecad` | 以 FreeCAD / FreeCADCmd 为几何后端，支持交互式 CAD 编辑、特征树建模、FCStd 文件、STEP/BREP/IGES/STL 导入导出、Python API 脚本、宏与工作台开发。 |

### 网格生成

| Skill | 用途 |
|---|---|
| `vibeflow-mesh` | 网格策略选择与生成，覆盖 `blockMesh`、Gmsh、`snappyHexMesh` 及混合方案；管理边界层、y⁺ 目标、局部加密、特征捕捉、patch/region/zone 命名，以及 `checkMesh` 质量验证和 OpenFOAM 转换准备。 |

### CFD 求解器

| Skill | 用途 |
|---|---|
| `vibeflow-openfoam` | OpenFOAM 完整工作流：从 `caseDict` 生成 `C-run` case、网格转换、字典配置、求解器运行与调试；同时支持 UDF 开发模式（自定义求解器/库/边界条件/functionObject/fvOption）。 |
| `vibeflow-su2` | SU2 可压缩/不可压缩 CFD、气动分析、伴随灵敏度优化、网格变形与多物理场；生成 `.cfg`，运行 `SU2_CFD/SU2_DEF/SU2_DOT/SU2_SOL`，读取 `history.csv` 与体/面场输出。 |
| `vibeflow-openlb` | OpenLB 格子 Boltzmann 方法，适用于流动、传热、多相、多孔介质与粒子耦合；处理 C++ 应用、格子单位转换、几何指示器、边界条件、并行编译与 VTK 输出。 |
| `vibeflow-nektar` | Nektar++ 高阶谱/hp 元方法 CFD 与 PDE，适合高精度流场、波动、稳定性分析；生成 XML session 文件，运行 `IncNavierStokesSolver`，使用 `NekMesh`/`FieldConvert` 进行网格处理与后处理。 |
| `vibeflow-fds` | FDS 火灾动力学仿真，涵盖火焰、烟气扩散、通风、热辐射、喷淋、热危害评估；生成 `.fds` 输入，读取 `_hrr.csv`、`_devc.csv`、切片与 Smokeview 文件。 |

### 结构 FEM / 多物理场

| Skill | 用途 |
|---|---|
| `vibeflow-calculix` | CalculiX 结构 FEM，覆盖线性/非线性静力、热-结构耦合、接触、模态、屈曲、准静态/瞬态分析；生成 Abaqus 风格 `.inp` 文件，运行 `ccx`，读取 `.frd/.dat/.sta`。 |
| `vibeflow-code-aster` | Code_Aster 结构 FEM 与多物理场；生成 `.comm/.export` 命令文件，处理 MED 网格，运行 `run_aster`，读取 `.rmed/.resu/.mess` 输出。 |
| `vibeflow-elmer` | Elmer 多物理场 FEM，支持热传导、结构力学、流-固/热-结构耦合、电磁场、Poisson/Helmholtz 等；生成 `.sif` 求解器输入，使用 `ElmerSolver`/`ElmerGrid`。 |
| `vibeflow-moose` | MOOSE 多物理场应用框架；生成 `.i` HIT 输入文件，运行各类 MOOSE 应用（Kernel/BC/Material/Action/Executioner），支持 UDF 应用/模块开发与 TestHarness 验证。 |
| `vibeflow-openradioss` | OpenRadioss 显式动力学，适用于碰撞、冲击、跌落、爆炸、成形、高速接触与大变形；生成 Starter/Engine 卡片，读取时程与动画输出。 |
| `vibeflow-fenics` | FEniCS/FEniCSx Python 驱动 FEM，快速实现弱形式 PDE、研究型多物理场原型与自定义变分形式；处理 `dolfinx`、`ufl`、`basix`、MPI/PETSc 以及 Gmsh/XDMF 网格标签。 |
| `vibeflow-freefem` | FreeFEM 脚本式 FEM 原型验证，灵活表达弱形式（Poisson、弹性、Stokes/NS、热传导、波动、优化、反问题等）；适合在迁移到大型求解器前快速验证数值方法。 |

### 分子动力学

| Skill | 用途 |
|---|---|
| `vibeflow-lammps` | LAMMPS 分子动力学与粒子仿真，处理 MD、颗粒系统、原子材料、软物质、热传导、扩散、碰撞与粗粒化模拟；生成 `in.*` 脚本与 `data.*` 结构文件，输出轨迹、RDF、MSD、应力-应变曲线等统计量。 |

### 数值计算

| Skill | 用途 |
|---|---|
| `vibeflow-scilab` | Scilab 数值计算与工程脚本，用于矩阵计算、控制系统、优化、信号处理、统计分析以及 CFD/FEM/MD 结果的轻量级数值后处理；生成 `.sce`/`.sci` 脚本与 Xcos 模型。 |

### 后处理与报告

| Skill | 用途 |
|---|---|
| `vibeflow-postprocess` | 从求解器结果中提取可回答用户问题的证据：Python 图表、时程曲线、参数对比、ParaView/pvpython 切片/等值面/流线场景、动画与 `D-post/` 下的报告就绪制品。 |
| `vibeflow-report` | 将 `A-geo`、`B-mesh`、`C-run`、`D-post` 的全部制品与 `caseDict` 整合，生成可追溯的 `E-report/report.md`，包含问题定义、假设、几何/网格/物理/数值设置、结果分析、局限性与结论。 |

---

## 工作流概览

```
用户需求
   │
   ▼
[case-dict]  ──── 建立/补全 0-caseDict/caseDict（唯一参数源）
   │
   ├─[toolchain]  环境与工具链就绪检查
   │
   ▼
[geometry / freecad]  ──── 参数化几何建模 → A-geo/
   │
   ▼
[mesh]  ──── 网格生成与质量验证 → B-mesh/
   │
   ▼
[openfoam / su2 / openlb / nektar / fds /        ──── 求解器运行 → C-run/
 calculix / code-aster / elmer / moose /
 openradioss / fenics / freefem / lammps]
   │
   ▼
[postprocess]  ──── 数据提取、图表、可视化 → D-post/
   │
   ▼
[report]  ──── 报告生成 → E-report/report.md
```

每个阶段均以 `caseDict` 作为唯一参数源，阶段间交接须通过 `caseDict.workflowState` 记录进度；如当前阶段信息不足，必须回退补全，不得凭假设推进。

---

## Skill 文件结构

每个 skill 目录包含：

```
vibeflow-<name>/
├── SKILL.md          # 主技能文件：触发条件、工作流、决策规则、参考文档索引
└── references/       # 支撑参考文档（策略手册、实用技巧、字典映射等）
    ├── *-playbook.md
    └── *-practical-tips.md / *-strategy.md / ...
```

`SKILL.md` 包含 YAML frontmatter（`name`、`description`），智能体根据 `description` 进行语义匹配，在任务命中时通过 `read_file` 加载完整指令。

---

## 使用方式

在配置了 VibeFlow Studio 或兼容 Copilot Agent 的环境中，将本仓库的 skill 路径注册到 Agent 的 `skills` 列表（参见 CLAUDE.md 中的 `## Skills` 段落）。智能体将在执行对应阶段时自动加载相关 `SKILL.md`。

```yaml
# .claude/CLAUDE.md 片段示例
## Skills
`vibeflow-case-dict`, `vibeflow-toolchain`, `vibeflow-geometry`,
`vibeflow-mesh`, `vibeflow-openfoam`, `vibeflow-postprocess`, `vibeflow-report`
# ... 按需添加其他 solver skills
```

---

## 许可证

本项目遵循与 VibeFlow Studio 相同的开源协议。各参考软件（OpenFOAM、SU2、CalculiX、Code_Aster、Elmer、MOOSE、FDS、FEniCS、FreeFEM、LAMMPS、Scilab、OpenLB、Nektar++、OpenRadioss、FreeCAD）均为各自独立的开源项目，请遵守其对应许可证。
