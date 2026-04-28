# 第 1 周：环境搭建、界面熟悉、单自由度振动建模

> **阶段**: A — 基础认知与工作流熟悉
> **时间**: 第 1-7 天
> **目标**: 完成 COMSOL 安装配置与界面熟悉，建立第一个单自由度振动模型，理解 FEM 仿真基本流程。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 1 天 | 软件安装与配置 | COMSOL 安装、模块验证、MATLAB LiveLink 配置 | 2h |
| 第 2 天 | 界面熟悉与基础操作 | Model Builder 导航、几何创建、材料设置 | 1.5h |
| 第 3 天 | 网格划分入门 | 网格类型、尺寸控制、质量检查 | 1h |
| 第 4 天 | 单摆建模 (1) | 质量-弹簧系统建模、瞬态求解 | 2h |
| 第 5 天 | 单摆建模 (2) | 参数化、能量分析、与解析解对比 | 2h |
| 第 6 天 | FEM 理论基础 | 有限元方法基本概念阅读 | 1.5h |
| 第 7 天 | 周末总结 | 回顾本周内容，整理学习笔记 | 2h |

---

## 每日详细计划

### 第 1 天：软件安装与配置

**学习目标**: 完成 COMSOL 及其相关工具的安装配置，验证许可完整性。

**具体活动**:

1. **检查 COMSOL 安装** (20min)
   - 确认已安装的 COMSOL 版本（例如 6.0 / 6.1 / 6.2）
   - 验证所有模块是否可用：`File → License → Licensed Modules`
   - 确认以下关键模块已授权：
     - [ ] Multibody Dynamics Module
     - [ ] Structural Mechanics Module
     - [ ] Heat Transfer Module
     - [ ] CFD Module (Laminar Flow)
     - [ ] LiveLink for MATLAB

2. **配置 MATLAB LiveLink** (40min)
   - 打开 COMSOL → `File → Preferences → LiveLink Products`
   - 确认 MATLAB 安装路径被正确识别
   - 运行测试连接：
     ```matlab
     addpath('C:\Program Files\COMSOL61\mli');
     mphstart;
     ```
   - 如果遇到问题，参考：
     - Windows: 以管理员身份运行 MATLAB 和 COMSOL
     - 检查 PATH 环境变量是否包含 COMSOL bin 目录

3. **配置 Python API (可选)** (30min)
   - 验证 Python 安装路径
   - 参考 `Help → Programming Reference Manual` 配置接口
   - 运行连接测试脚本

4. **熟悉 COMSOL 目录结构** (30min)
   - 了解以下目录内容：
     - `doc/` — 文档手册
     - `models/` — 模型库
     - `mli/` — MATLAB LiveLink 接口
     - `applibraries/` — 应用库

**预期产出**:
- 确认所有模块授权
- MATLAB 中成功运行 `mphstart` 无报错
- 记录安装配置过程中的问题与解决

**自检清单**:
- [ ] COMSOL 可正常启动
- [ ] 所有模块已授权
- [ ] MATLAB LiveLink 连接成功
- [ ] 已阅读 License 中模块列表

---

### 第 2 天：界面熟悉与基础操作

**学习目标**: 熟练掌握 COMSOL 界面的核心区域和基本操作流程。

**具体活动**:

1. **界面导览** (30min)
   - 识别以下关键区域：
     - Model Builder 树状结构（模型构建器）
     - Settings 窗口（参数设置面板）
     - Graphics 窗口（图形显示区域）
     - Messages/Progress/Log 窗口
   - 理解 Model Builder 节点类型：
     - Global Definitions（全局定义）：参数、变量、函数
     - Component（组件）：几何、材料、物理场、网格
     - Study（研究）：求解器设置
     - Results（结果）：可视化与数据导出

2. **创建第一个空白模型** (30min)
   - `File → New → Blank Model`
   - 设置模型空间维度: `3D`
   - 添加第一个物理场: `Structural Mechanics → Solid Mechanics (solid)`
   - 选择研究类型: `Time Dependent`

3. **几何创建入门** (30min)
   - 使用基本几何体:
     - 创建块 (Block): `Geometry → Block`
     - 创建球体 (Sphere): `Geometry → Sphere`
     - 创建圆柱 (Cylinder): `Geometry → Cylinder`
   - 练习布尔操作:
     - Union（并集）
     - Difference（差集）
     - Intersection（交集）
   - 尝试 Work Plane 和 Extrude

4. **材料设置入门** (30min)
   - 添加材料: `Materials → Blank Material`
   - 查看内置材料库: `Materials → Add Material from Library`
   - 手动设置材料属性：
     - 密度 (Density) $\rho$
     - 杨氏模量 (Young's Modulus) $E$
     - 泊松比 (Poisson's Ratio) $\nu$

**预期产出**:
- 完成一个包含简单几何、材料的基本模型骨架
- 理解 Model Builder 各节点的作用和操作逻辑

**自检清单**:
- [ ] 能独立创建新模型并选择物理场
- [ ] 能创建基本几何体
- [ ] 能设置材料属性
- [ ] 了解如何从材料库添加材料

---

### 第 3 天：网格划分入门

**学习目标**: 掌握网格划分的基本概念和操作，理解网格对求解精度的影响。

**具体活动**:

1. **理论学习：网格基础** (15min)
   - 网格类型：
     - 自由四面体 (Free Tetrahedral) — 通用型
     - 扫掠网格 (Swept) — 规则几何
     - 映射网格 (Mapped) — 2D 规则区域
     - 边界层网格 (Boundary Layers) — 流体近壁面
   - 网格质量指标：偏斜度 (Skewness)、正交质量 (Orthogonal Quality)
   - 网格密度对精度和计算量的影响

2. **操作练习** (30min)
   - 创建一个简单长方体，练习不同网格类型：
     - `Mesh → Free Tetrahedral` → `Build All`
     - 尝试不同尺寸预设置：
       - Extremely Fine → Coarser
     - 观察网格密度变化
   - 使用 `Statistics` 查看网格质量

3. **网格收敛性实验** (30min)
   - 对一个简单模型（如悬臂梁）使用 3 种不同密度的网格求解
   - 对比结果差异，理解"网格收敛"的概念

4. **自定义网格控制** (15min)
   - 在关键区域使用 Size 节点局部细化
   - 使用 Distribution 节点控制边界层网格

**预期产出**:
- 为一个简单几何生成 3 种不同密度的网格
- 完成网格质量检查
- 记录不同网格密度对结果的影响

**自检清单**:
- [ ] 能生成自由四面体网格
- [ ] 能看懂网格质量统计
- [ ] 理解网格收敛概念
- [ ] 会使用局部网格细化

---

### 第 4 天：单摆建模 (1) — 质量-弹簧-阻尼系统

**学习目标**: 建立第一个完整的单自由度振动模型，掌握瞬态分析全流程。

**具体活动**:

1. **理论回顾** (15min)
   - 单自由度振动方程：
     $$m\ddot{x} + c\dot{x} + kx = F(t)$$
   - 无阻尼固有频率：$\omega_n = \sqrt{k/m}$
   - 阻尼比：$\zeta = c/(2\sqrt{km})$
   - 临界阻尼：$\zeta = 1$

2. **模型构建** (60min)
   - 创建 3D 模型，选择 `Solid Mechanics`, `Time Dependent`
   - 几何：创建一个简单的块体 ($0.01 \times 0.01 \times 0.01$ m)
   - 材料：使用内置材料 `Structural Steel`
   - 物理场设置：
     - `Point Mass` 节点：在块体质心附加质量
     - `Spring Foundation` 节点：设置弹簧刚度 $k = 1000$ N/m
     - `Fixed Constraint` 节点：固定弹簧另一端
     - 初始条件：初始位移 $x_0 = 0.1$ m（或初始速度 $v_0 = 1$ m/s）
   - 网格：使用 `Free Tetrahedral`，Normal 尺寸
   - 研究设置：时间范围 $[0, 5]$ s，步长 $0.01$ s

3. **求解与结果** (30min)
   - 运行研究
   - 绘制位移-时间曲线：
     - `Results → 1D Plot Group → Point Graph`
     - 选择质量点位置
     - Y 轴数据：`Displacement field, Z component`
   - 保存模型为 `single_dof_spring.mph`

4. **验证** (15min)
   - 理论固有频率：$\omega_n = \sqrt{1000/m}$ Hz
   - 观察数值结果是否与理论一致
   - 查看总能量演化（动能+势能）

**预期产出**:
- 完整的 `single_dof_spring.mph` 模型文件
- 位移-时间曲线截图
- 记录理论值与仿真值的对比

**自检清单**:
- [ ] 模型能成功求解
- [ ] 位移曲线呈现预期的正弦衰减
- [ ] 理解 Point Mass、Spring Foundation 节点的作用
- [ ] 会设置瞬态研究的时间范围和步长

---

### 第 5 天：单摆建模 (2) — 参数化、能量分析与验证

**学习目标**: 在第 4 天模型基础上进行参数化研究，深入理解系统行为。

**具体活动**:

1. **参数化设置** (30min)
   - 在 `Global Definitions → Parameters` 中定义参数：
     ```
     m   = 1      [kg]    质量
     k   = 1000   [N/m]   弹簧刚度
     c   = 5      [N·s/m] 阻尼系数
     x0  = 0.1    [m]     初始位移
     v0  = 0      [m/s]   初始速度
     ```
   - 将物理场中的硬编码值替换为参数引用

2. **阻尼效应研究** (30min)
   - 创建 `Parametric Sweep`：
     - 扫描参数：$c = [0, 2, 10, 20, 40]$ N·s/m
     - 对应阻尼比：$\zeta = [0, 0.032, 0.158, 0.316, 0.632]$
   - 运行扫描
   - 将不同阻尼下的位移曲线叠加在同一图中
   - 标注欠阻尼、临界阻尼、过阻尼区域

3. **能量分析** (30min)
   - 在结果中计算：
     - 动能：$E_k = \frac{1}{2}m\dot{x}^2$
     - 弹性势能：$E_p = \frac{1}{2}kx^2$
     - 总能量：$E_{total} = E_k + E_p$
   - 绘制能量-时间曲线
   - 验证无阻尼时总能量守恒，有阻尼时能量衰减

4. **与解析解对比** (30min)
   - 无阻尼解析解：$x(t) = x_0\cos(\omega_n t) + \frac{v_0}{\omega_n}\sin(\omega_n t)$
   - 在 MATLAB 中计算解析解并与 COMSOL 结果叠加对比
   - 计算相对误差（应 < 1%，若误差较大则细化网格或时间步）

**MATLAB LiveLink 验证脚本**:

```matlab
% 连接模型
model = mphload('single_dof_spring.mph');

% 提取仿真结果
t_sim = mphglobal(model, 't');
x_sim = mphglobal(model, 'comp1.u');

% 计算解析解
m = 1; k = 1000; c = 0;
x0 = 0.1; v0 = 0;
wn = sqrt(k/m);
x_analytic = x0 * cos(wn * t_sim) + v0/wn * sin(wn * t_sim);

% 对比绘图
figure;
plot(t_sim, x_sim, 'b-', 'LineWidth', 2); hold on;
plot(t_sim, x_analytic, 'r--', 'LineWidth', 2);
xlabel('Time (s)'); ylabel('Displacement (m)');
legend('COMSOL', 'Analytic');
title('Single DOF Vibration: COMSOL vs Analytic');

% 计算误差
error = max(abs(x_sim - x_analytic));
fprintf('Maximum absolute error: %e\n', error);
```

**预期产出**:
- 参数化模型（可变 $m, k, c, x_0, v_0$）
- 阻尼效应对比图
- 能量演化曲线
- 与解析解对比验证报告

**自检清单**:
- [ ] 会定义和使用全局参数
- [ ] 能运行参数化扫描
- [ ] 掌握了能量计算和后处理
- [ ] 能对比仿真与解析解

---

### 第 6 天：FEM 理论基础

**学习目标**: 补充必要的有限元方法基础知识，为后续学习提供理论支撑。

**具体活动**:

1. **FEM 核心概念阅读** (45min)
   - 阅读以下概念（建议使用推荐教材或在线资源）：
     - 强形式 vs 弱形式 (Strong vs Weak Form)
     - 伽辽金方法 (Galerkin Method)
     - 形函数 (Shape Functions) / 基函数 (Basis Functions)
     - 单元刚度矩阵的组装 (Assembly)
     - 边界条件的施加 (Dirichlet / Neumann)
   - 重点关注：这些概念在 COMSOL 中是如何自动处理的

2. **COMSOL 中的 FEM 实现** (30min)
   - 查看 COMSOL 中的方程视图：
     - 右键点击物理场节点 → `Equation View`
     - 观察 COMSOL 自动生成的弱形式方程
   - 理解 `Elemental` 和 `Global` 方程的区别
   - 查看求解器日志中的矩阵信息

3. **时域积分方法介绍** (15min)
   - BDF (Backward Differentiation Formula) — 隐式方法，稳定性好
   - Generalized-alpha — 二阶精度，可控制数值阻尼
   - 在 `Study → Time Dependent → Solver Configuration` 中查看求解器设置

**推荐阅读章节**:

- **Logan 教材**: 第 1-3 章（FEM 基本概念和 1D 问题）
- **Hughes 教材**: 第 1 章（FEM 概述），第 9 章（动力学）
- 或观看推荐的在线课程前 2-3 讲

**预期产出**:
- 阅读笔记（建议存入 `docs/` 目录）
- 对 FEM 基本概念建立直观理解
- 理解 COMSOL 中方程视图的含义

**自检清单**:
- [ ] 理解强形式与弱形式的区别
- [ ] 了解形函数的作用
- [ ] 会查看 COMSOL 中的方程视图
- [ ] 了解 BDF 和 Generalized-alpha 求解器的区别

---

### 第 7 天：周末总结与回顾

**学习目标**: 回顾本周所学，整理成结构化的学习笔记，规划下周学习。

**具体活动**:

1. **本周回顾** (30min)
   - 逐天回顾第 1-6 天的学习内容
   - 检查自检清单是否全部完成
   - 识别尚未掌握的概念和操作

2. **笔记整理** (40min)
   - 将本周的零散笔记整理到 `docs/` 目录下的结构化笔记中
   - 推荐笔记结构：
     ```
     docs/
     ├── week01_notes.md      # 本周学习笔记
     ├── COMSOL_basics.md      # COMSOL 基础操作备忘
     ├── FEM_theory_notes.md   # FEM 理论笔记
     └── troubleshooting.md    # 问题与解决方案
     ```
   - 模型文件整理到 `models/` 目录

3. **模型归档** (30min)
   - 将 `single_dof_spring.mph` 保存到 `models/week01/`
   - 添加必要的说明文档

4. **预习下周内容** (20min)
   - 阅读 Week02.md 的每日计划
   - 准备需要的参考材料

5. **日志更新** (20min)
   - 在 README.md 的学习日志表中填写本周记录

**本周交付物清单**:

- [ ] `models/week01/single_dof_spring.mph` — 单自由度振动模型
- [ ] `docs/week01_notes.md` — 本周学习笔记
- [ ] 参数化扫描的阻尼对比图
- [ ] 与解析解的对比验证结果
- [ ] README.md 学习日志更新

**本周里程碑检查**:

| 检查项 | 完成情况 |
|--------|----------|
| COMSOL 安装配置完毕，全模块可用 | 🟡 / 🟢 |
| 理解 Model Builder 结构和操作流程 | 🟡 / 🟢 |
| 能独立创建几何、设置材料、划分网格 | 🟡 / 🟢 |
| 完成了单自由度振动建模与求解 | 🟡 / 🟢 |
| 能运行参数化扫描 | 🟡 / 🟢 |
| 了解 FEM 基本概念 | 🟡 / 🟢 |
| 学习了能量分析和验证方法 | 🟡 / 🟢 |

---

## 补充资源

- [COMSOL 入门教程视频 (YouTube)](https://www.youtube.com/@COMSOLMultiphysics)
- [COMSOL 官方文档：Structural Mechanics Module User's Guide](https://doc.comsol.com/)
- [FEM 基础：Logan《有限元方法基础教程》第 1-3 章]
- [MIT OCW: Finite Element Procedures for Solids and Structures](https://ocw.mit.edu/)

---

## 常见问题

**Q: 求解器报告 "Singular matrix" 错误**
A: 通常意味着约束不足。检查是否有未约束的自由度，确保 Fixed Constraint 或类似边界条件已正确设置。

**Q: 网格划分失败**
A: 几何可能存在微小间隙或尖锐边角。尝试使用 `Form Union` 而不是 `Form Assembly`，或先简化几何。

**Q: MATLAB LiveLink 连接失败**
A: 确保 MATLAB 和 COMSOL 版本兼容，以管理员身份运行，检查 PATH 环境变量。具体版本兼容性见 COMSOL 官方文档。
