# Simulink FOC Skills

**理解控制需求、设计控制结构、决定怎样搭建 Simulink 模型，是 AI 本身的能力。Skill 的作用是约束 AI 的工作方式，明确哪些地方可以改、哪些条件必须保留，以及用什么结果证明任务完成。**

即使没有这三份 Skill，懂控制原理、能调用 MATLAB 和 Simulink 的 AI 也可以搭建模型。那为什么还要写 Skill？

工程中有许多要求，单看一句需求很难知道。比如，控制器的端口顺序已经和固件绑定，PI 参数来自台架整定，采样时刻由 PWM 触发。把这些约束写成可复用的检查步骤，AI 每次动手前就有明确的依据，使用者也能按同一套标准验收。

## 只说一句“帮我整理电流环”，AI 应该做到哪一步？

假设已有一套能运行的 PMSM 双闭环模型，你希望把 d、q 两条支路整理清楚，同时保留原来的控制效果。

1. **先看原模型。** AI 顺着电流采样、坐标变换、PI 调节和 SVPWM 读图，找出交叉走线和重复信号。修改前记录端口顺序、采样周期、PI 参数和原工况波形。
2. **只改约定的部分。** 如果只是整理布局，就对齐两条支路，理顺连线，保留端口映射、增益、限幅和复位逻辑。即使 AI 认为调参能改善波形，也要把建议单独列出。
3. **把结果交给人核对。** 看保存后的模型能否沿着信号读通。若重组了子系统，再用相同初始条件和负载阶跃回放，逐点比较 `id`、`iq` 和三相占空比。出现差异时，指出第一个不同的采样点和对应信号。

例如，重排后两根同类型信号接反，模型仍可能通过结构检查。对照原来的端口映射和波形，才能发现这类问题。如果没有原始数据，AI 就应明确写出哪些对比尚未完成。

## AI、Skill 和工具怎样配合

| 分工 | 在电流环例子里做什么 |
| --- | --- |
| AI 做判断 | 理解“整理”指的是布局还是结构重构，判断哪些信号属于同一条支路，选择具体改法。 |
| Skill 定约束 | 写明修改范围、必须保留的控制行为、应执行的检查和交付证据。 |
| 工具执行操作 | AI 通过 `model_read` 查看连接，用 `model_edit` 修改布局，再用 `model_check` 检查结构。需要对比波形时，由 Simulink 运行仿真。 |
| 脚本检查可量化的条件 | 检查块边界、采样配置和编译类型等。某项检查通过，只能说明这一项满足脚本中的判据。 |

同一份 Skill 交给不同的 AI，搭出来的模型仍可能不同。AI 对控制原理的理解、读取到的工程信息和可调用的工具，都会影响结果。评价一份 Skill 是否有用，可以拿同一个工程重复测试，检查 AI 有没有擅自调参、漏接信号，或者在没有跑过仿真时就宣称结果一致。

能用程序明确判断的条件，可以进一步写进脚本。例如，本仓库的构建脚本会在任一部署审计出现 `FAIL` 时停止。至于电流环的动态响应是否符合目标，还要看给定工况下的仿真或实测结果。

## 按任务选用 Skill

| 任务 | 使用哪份 Skill | 重点约束 |
| --- | --- | --- |
| 新建、整理或移植模型 | [`simulink-readable-modeling`](skills/simulink-readable-modeling/SKILL.md) | 按信号流程分层，明确端口单位与周期，分开控制器和试验台，核对重构前后的行为。 |
| 检查已有模型 | [`simulink-model-auditor`](skills/simulink-model-auditor/SKILL.md) | 只读检查任意模型或子系统的连接、求解器、采样、类型、引用和字典。FOC 模型再做专项审计。 |
| 设计或修改 PMSM / BLDC 的 FOC 控制器 | [`embedded-foc-simulink-codegen`](skills/embedded-foc-simulink-codegen/SKILL.md) | 明确 Clarke/Park 约定、dq 电流环、速度环、SVPWM、启动切换、位置反馈、多速率时序和代码生成边界。 |

只想检查现有模型时，直接用审计 Skill。需要重构 FOC 控制器时，可以组合三份 Skill，分别约定控制行为、图纸组织和验收方法。

### 同一个项目怎么交付

使用 `simulink-readable-modeling` 新建、修改或重打包模型时，先确定交付形式。已经指定过的选择直接沿用。

1. **单文件 `.slx`**。模型和参数放在一起，适合独立运行和分享。
2. **双文件 `.slx` + `.sldd`**。数据字典集中管理电机参数、控制增益和查表数据。两个文件同名、放在同一目录，例如 `MotorControl.slx` 和 `MotorControl.sldd`。使用时打开 `.slx`。
3. **由 AI 选择**。AI 根据用途和参数依赖在前两种形式中选一种，并说明理由。

仿真交付使用 `simulation` 审计，在干净的 MATLAB 会话和仅有所选文件的目录中打开主模型，直接运行内置工况。公开仿真示例不附 `.m`。

使用 Embedded Coder 生成嵌入式 C 时，对指定控制器使用 `deployment` 审计。当前脚本要求数据字典可解析。教学版使用单文件时，可另外准备带字典的构建副本，用同一组输入核对仿真与生成的 C 代码输出。

## 模型展示

### FOC 闭环仿真系统

控制器与逆变器、PMSM 电机对象分离，形成完整的闭环仿真平台。

[![FOC 闭环仿真系统](skills/embedded-foc-simulink-codegen/assets/speedloop-system-overview.png)](skills/embedded-foc-simulink-codegen/assets/speedloop-system-overview.png)

### FOC 控制器架构

速度环生成 q 轴电流参考，快速电流环完成坐标变换、电流调节和 PWM 调制。

[![FOC 控制器架构](skills/embedded-foc-simulink-codegen/assets/foc-controller-architecture.png)](skills/embedded-foc-simulink-codegen/assets/foc-controller-architecture.png)

### dq 电流环与 SVPWM

快速控制链包含 Clarke、Park、dq 电流 PI、反 Park、SVPWM、启动和闭环切换逻辑。

[![dq 电流环与 SVPWM](skills/embedded-foc-simulink-codegen/assets/foc-current-loop.png)](skills/embedded-foc-simulink-codegen/assets/foc-current-loop.png)

## 硬件适配与观测器

涉及硬件时，AI 先用 `ControlPlatformProfile` 记录目标平台，再按实际 MCU 或 DSP 的外设和调度安排设计接口。以 STM32G4 为例，可对应到 TIM1、ADC、OPAMP、COMP/DAC、FDCAN 和 MCSDK。下面这些项目需要结合模型、固件或实测记录逐项核对。

- PWM 与电流采集时序、模拟前端增益与偏置、独立过流关断。
- I-F 启动、观测器切换、Hall/编码器非法状态、插值和零速反转。
- Luenberger、SMO、EKF、非线性磁链观测器各自的参数、数值稳定性和验证指标。
- 生成模型初始化与快速步函数的真实固件调用位置。
- UART、CAN、USB 或其他遥测标定数据的限幅、原子更新和快速环隔离。
- 厂商电机控制 SDK 与 Simulink 生成控制器的外设和调度所有权。

详细执行规则位于 [`hardware-integration-and-observers.md`](skills/embedded-foc-simulink-codegen/references/hardware-integration-and-observers.md)。

## 安装与工具配置

这三份 Skill 可以按任务选用。要让 AI 在本机实际操作模型，还需要可用的 MATLAB、Simulink、相应产品和工具连接。以下是本仓库配合使用的 MathWorks 项目。

- [Simulink Agentic Toolkit](https://github.com/simulink/simulink-agentic-toolkit) 提供读取、编辑、检查和测试模型的工具与工作流程。
- [MATLAB Agentic Toolkit](https://github.com/matlab/matlab-agentic-toolkit) 提供 MATLAB 任务相关的 Skill。
- [MATLAB MCP Core Server](https://github.com/matlab/matlab-mcp-core-server) 让支持 MCP 的 AI 客户端连接 MATLAB。

### 让 Codex 协助配置

```text
帮我配置 https://github.com/YANG985-CMD/embedded-foc-simulink-codegen 里的三份 Skill，
以及 README 链接的 MathWorks 官方工具和 Skill。先检查已有安装，保留现有配置。
配置后列出能调用的工具，并用只读操作验证连接。未能验证的部分请说明原因。
```

### 手动安装本仓库的 Skill

首次安装时，在 PowerShell 执行以下命令。

```powershell
git clone https://github.com/YANG985-CMD/embedded-foc-simulink-codegen.git .\simulink-skills
Copy-Item .\simulink-skills\skills\embedded-foc-simulink-codegen `
  "$HOME\.codex\skills\embedded-foc-simulink-codegen" -Recurse
Copy-Item .\simulink-skills\skills\simulink-model-auditor `
  "$HOME\.codex\skills\simulink-model-auditor" -Recurse
Copy-Item .\simulink-skills\skills\simulink-readable-modeling `
  "$HOME\.codex\skills\simulink-readable-modeling" -Recurse
```

也可以单独安装清晰建模 Skill。要使用 FOC 代码生成门禁，需要同时安装 `embedded-foc-simulink-codegen` 和 `simulink-model-auditor`。

## 使用示例

### 整理模型并验证行为

```text
使用 $simulink-readable-modeling 参考已有工程重构这个模型。
让主控制链、d/q 支路、端口和采样周期便于人阅读，把控制器与试验台分开。
保留原有参数和算法，并对比重构前后的相同工况数据。
```

### 只读审计

```text
使用 $simulink-model-auditor 审计这个 Simulink 模型。先调用官方
model_overview、model_read、model_check，再运行 simulation profile 的本地审计。
不要修改模型，也不要生成代码。
```

### 设计 FOC 控制器

```text
使用 $embedded-foc-simulink-codegen 为目标 MCU/DSP 创建一个 PMSM FOC 控制器。
使用官方 Simulink MCP 修改模型，完成后调用 $simulink-model-auditor 做通用和 FOC 专项审计。
这次只做模型和审计，列出尚未核实的目标平台参数。
```

## 本地审计脚本

从仓库根目录运行示例。请把示例文件和控制器路径换成实际值。若 MATLAB 已打开同名模型，先核对文件完整路径及未保存的改动。

普通模型只需通用审计。FOC 模型先做通用审计，再对同一个模型、同一个控制器和同一种配置做专项审计。下面演示部署前检查，仿真检查时把 `profile` 改成 `'simulation'`。

```matlab
addpath('skills/simulink-model-auditor/scripts');
modelFile = 'motor_control.slx';
controller = 'motor_control/FOC_Controller';
profile = 'deployment';

generic = audit_simulink_model(modelFile, ...
    'Scope', controller, 'Profile', profile, 'Compile', true, ...
    'OutputFile', 'artifacts/simulink-audit.json');
foc = audit_embedded_foc_model(modelFile, ...
    'ControllerPath', controller, 'Profile', profile, 'Compile', true, ...
    'OutputFile', 'artifacts/foc-audit.json');
```

`Scope` 和 `ControllerPath` 指向同一控制器。求解器和数据字典属于整个模型，FOC 脚本还会在全模型查找 Rate Transition 和可识别的 PID 模块。阅读报告时，按实际模块路径区分控制器和试验台的问题。

审计脚本可编译模型，不保存修改。两份报告各自给出状态。

| 状态 | 含义 |
| --- | --- |
| `READY` | 本次执行的脚本检查全部通过。 |
| `REVIEW` | 没有 `FAIL`，仍有 `WARN` 需要结合工程判断。 |
| `NOT_READY` | 至少有一项 `FAIL`，按检查编号和模块路径定位原因。 |

按任务补充 `model_test` 行为测试、Model Advisor 检查、SIL/PIL 对比、目标机时序或硬件保护验证，分别报告已取得的证据。

### 检查已打开模型的布局

```matlab
addpath('skills/simulink-readable-modeling/scripts');
layout = audit_readable_layout('motor_control', 'Recursive', true);
```

该工具不加载、编译、修改或保存模型。报告列出实际覆盖的视图。块边界检查不包含标签范围和线的路由，需结合实际图形检查。详见 [布局检查说明](skills/simulink-readable-modeling/references/layout-audit.md)。

## 代码生成门禁

**只有用户明确要求为指定对象生成代码时，才传入 `ConfirmBuild=true`。** 这个参数表示调用方确认了授权，脚本无法判断用户原话。单纯整理或审计模型时，跳过本节。

当前 `deployment` 配置检查可解析的数据字典、`ert.tlc` 和 C99 等条件。FOC 专项脚本还检查 `ProdHWDeviceType` 是否包含 `ARM` 或 `Cortex`。其他架构的 DSP 即使控制逻辑适用，也可能在这里失败。此时保留真实硬件配置，说明不匹配的检查项，按目标平台另行验证。

```matlab
addpath('skills/simulink-model-auditor/scripts');
addpath('skills/embedded-foc-simulink-codegen/scripts');
build = run_embedded_foc_codegen('motor_control.slx', ...
    'ControllerPath', 'motor_control/FOC_Controller', ...
    'ConfirmBuild', true);
```

`run_embedded_foc_codegen` 会自行执行两份带编译检查的部署审计。未确认构建或任一报告有 `FAIL` 时，脚本停止。仅有 `WARN` 时脚本仍可继续，交付时应说明警告的影响。脚本内部调用一次 `slbuild`，无需再次手动调用。

## 验证

```matlab
results = runtests('tests');
assertSuccess(results);
```

GitHub Actions 使用 MathWorks 官方 `setup-matlab@v3` 和 `run-tests@v3`，以 R2024b 作为稳定测试基线。CI 不执行真实 Embedded Coder 构建。

本地测试可通过环境变量 `SIMULINK_SKILL_TEST_TMP` 指定临时夹具目录。未设置时使用 MATLAB 默认临时目录。

## 目录

```text
skills/embedded-foc-simulink-codegen/  FOC 执行 Skill
skills/simulink-model-auditor/        通用 + FOC 审计 Skill
skills/simulink-readable-modeling/    清晰建模、布局重构与模块移植 Skill
tests/                               三个 Skill 的 MATLAB utility tests
.github/workflows/matlab-tests.yml    GitHub Actions
```

## 反馈

欢迎通过 [GitHub Issues](https://github.com/YANG985-CMD/embedded-foc-simulink-codegen/issues) 或 [1829631824@qq.com](mailto:1829631824@qq.com) 反馈问题。请尽量附上任务描述、MATLAB 版本、所用 Skill 和可复现的现象。
