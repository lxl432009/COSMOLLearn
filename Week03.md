# 第 3 周：两连杆机构 (Double Pendulum) 基础

> **阶段**: B — 1D/2D 动力学与小型多体系统
> **时间**: 第 15-21 天
> **目标**: 掌握 COMSOL Multibody Dynamics 模块，建立两连杆机构模型并完成动力学仿真。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 15 天 | Multibody Dynamics 模块概览 | 模块接口介绍、关键概念（刚体、关节、约束） | 1.5h |
| 第 16 天 | 两连杆建模 (1) | 几何创建、刚体定义、铰链关节 | 2h |
| 第 17 天 | 两连杆建模 (2) | 求解设置、初始条件、运行求解 | 2h |
| 第 18 天 | 结果分析与验证 | 能量守恒验证、与解析解对比 | 2h |
| 第 19 天 | 参数化研究 | 改变杆长、质量，观察行为变化 | 2h |
| 第 20 天 | 理论背景 | 多体动力学理论：拉格朗日方程、约束动力学 | 1.5h |
| 第 21 天 | 周末总结 | 回顾、笔记整理、规划下周 | 2h |

---

## 每日详细计划

### 第 15 天：Multibody Dynamics 模块概览

**学习目标**: 了解 Multibody Dynamics 模块的核心概念和接口结构。

**具体活动**:

1. **理论学习：多体动力学基础** (30min)
   - 核心概念：
     - 刚体 (Rigid Body)：不考虑变形的物体，6 个自由度
     - 柔性体 (Flexible Body)：考虑弹性变形的物体
     - 关节 (Joint)：约束两个刚体之间的相对运动
     - 约束方程 (Constraint Equations)
   - 常用关节类型：
     - 铰链 (Revolute Joint) — 1 个旋转自由度
     - 棱柱关节 (Prismatic Joint) — 1 个平移自由度
     - 圆柱关节 (Cylindrical Joint) — 1 旋转 + 1 平移
     - 万向节 (Universal Joint) — 2 个旋转自由度
     - 球铰 (Ball Joint) — 3 个旋转自由度
     - 固定 (Fixed Joint) — 0 自由度

2. **COMSOL 接口探索** (30min)
   - 新建模型，选择 `Multibody Dynamics (mbd)` 物理场
   - 浏览 Model Builder 中 mbd 节点下的子节点：
     - `Rigid Body`：刚体定义
     - `Flexible Body` / `Shell`：柔性体定义
     - `Revolute Joint`、`Prismatic Joint` 等各类关节
     - `Attachment`：刚体-关节连接辅助
   - 查看各节点的 `Help` 文档

3. **官方示例演示** (30min)
   - 打开 COMSOL Model Library 中的多体动力学示例：
     - `Multibody Dynamics → double_pendulum`
     - 运行并观察结果
     - 分析模型结构：
       - 如何定义两个刚体
       - 如何添加两个铰链关节
       - 初始条件如何设置
       - 结果如何可视化

**预期产出**:
- 了解 Multibody Dynamics 模块的核心功能
- 分析官方示例的建模思路
- 理解各关节类型的适用场景

**自检清单**:
- [ ] 理解刚体、柔性体、关节的基本概念
- [ ] 熟悉 COMSOL Multibody Dynamics 接口
- [ ] 查看并理解了官方 double_pendulum 示例
- [ ] 了解各类关节的适用范围

---

### 第 16 天：两连杆建模 (1) — 几何、刚体、关节

**学习目标**: 建立两连杆机构的几何模型，定义刚体和铰链关节。

**具体活动**:

1. **新建模型** (10min)
   - 模型维度: `3D`
   - 物理场: `Multibody Dynamics (mbd)`
   - 研究: `Time Dependent`

2. **几何创建** (20min)
   - 参数定义在 `Global Definitions → Parameters`：
     ```
     L1 = 0.5   [m]    连杆 1 长度
     L2 = 0.4   [m]    连杆 2 长度
     w  = 0.02  [m]    连杆截面宽度
     d  = 0.02  [m]    连杆截面厚度
     ```
   - 创建两个长方体：
     - Block 1: 尺寸 $L_1 \times w \times d$，位置在原点
     - Block 2: 尺寸 $L_2 \times w \times d$，位置在 $(L_1, 0, 0)$
   - 使用 `Form Union` 合并几何

3. **材料设置** (10min)
   - 添加 `Structural Steel` 材料
   - 材料自动赋给所有域

4. **刚体定义** (30min)
   - `Multibody Dynamics → Rigid Body` 节点 (×2)
   - 刚体 1: 选择 Block 1 域
     - 密度: 自动从材料继承
     - 如果需要对质量/惯性矩精确控制，手动设置
   - 刚体 2: 选择 Block 2 域

5. **铰链关节设置** (30min)
   - 关节 1 (连接大地与连杆 1)：
     - `Multibody Dynamics → Revolute Joint`
     - 源: `Rigid Body 1`
     - 位置: $(0, 0, 0)$，轴向: $(0, 0, 1)$（z 轴旋转）
     - 铰链轴方向决定了摆动的平面
   - 关节 2 (连接连杆 1 与连杆 2)：
     - `Multibody Dynamics → Revolute Joint`
     - 源: `Rigid Body 1`，目标: `Rigid Body 2`
     - 位置: $(L_1, 0, 0)$，轴向: $(0, 0, 1)$

6. **检查自由度** (10min)
   - 模型应具有 2 个旋转自由度
   - 使用 `Physics → Check` 确认无约束缺失

**预期产出**:
- 完整的几何 + 刚体 + 关节设置
- 在 Graphics 窗口中确认关节位置正确
- 保存为 `double_pendulum_base.mph`

**示意图**:

```
       z (out of page)
       ↑
  Joint 1 (0,0,0)         Joint 2 (L1,0,0)
    ────●────────────────────●──
        |  Rigid Body 1       |  Rigid Body 2
        |                     |
        ▼                     ▼
      gravity                gravity
```

**自检清单**:
- [ ] 正确设置了几何尺寸参数
- [ ] 两个刚体已正确定义
- [ ] 两个铰链关节位置和轴向正确
- [ ] 模型自由度为 2

---

### 第 17 天：两连杆建模 (2) — 求解与初始条件

**学习目标**: 设置初始条件和求解器参数，运行求解。

**具体活动**:

1. **重力设置** (10min)
   - 确认或添加重力：
     - `Multibody Dynamics` 默认包含重力
     - 默认重力方向：$-z$ (或 $-y$，取决于坐标设置)
     - 如果需要自定义：`mbd → Gravity` 节点
     - 设置 $g = 9.81$ m/s²

2. **初始条件设置** (20min)
   - `Multibody Dynamics → Initial Values`
   - 初始角度设置（通过铰链关节的初始位置）：
     - 方法 1：在 `Revolute Joint` 中设置初始旋转角度
       - 关节 1: 初始角度 $\theta_1(0) = \pi/2$ (90°)
       - 关节 2: 初始角度 $\theta_2(0) = 0$
     - 方法 2：通过初始位移指定
   - 初始角速度（可选）：
     - 关节 1: 初始角速度 $\dot{\theta}_1(0) = 0$
     - 关节 2: 初始角速度 $\dot{\theta}_2(0) = 0$

3. **求解器设置** (30min)
   - 时间范围：$[0, 10]$ s
   - 步长：$0.01$ s
   - 求解器选择：
     - 推荐: `BDF` (Backward Differentiation Formula)
     - 或 `Generalized-alpha`（适合多体系统，带数值阻尼控制）
   - 容差设置：
     - `Relative tolerance`: $10^{-3}$
     - `Absolute tolerance`: $10^{-4}$
   - 高级设置：
     - 启用 `Consistent initialization`（保证初始条件物理一致性）
     - 如果遇到收敛困难，减小初始步长

4. **运行求解** (10min)
   - 单击 `Study → Compute`
   - 监控求解进度和日志
   - 注意是否出现收敛问题

5. **快速结果查看** (20min)
   - 创建 `Results → 1D Plot Group`
   - 添加 `Point Graph`，选择关节 1 位置
   - Y 轴数据：选择关节旋转角度
   - 运行看看是否有合理的摆动行为

**常见求解问题**:

| 现象 | 可能原因 | 解决方案 |
|------|----------|----------|
| 求解开始即发散 | 初始条件不一致 | 减小初始步长；使用 Consistent initialization |
| 求解进度缓慢 | 时间步长过小 | 尝试 Generalized-alpha 求解器，增大时间步 |
| 结果异常（刚体飞走） | 约束条件不完整 | 检查铰链关节位置和轴向 |

**预期产出**:
- `double_pendulum_base.mph` 完成求解
- 初步结果：角度-时间曲线

**自检清单**:
- [ ] 正确设置了重力和初始条件
- [ ] 求解器参数配置合理
- [ ] 模型能够成功求解
- [ ] 初步结果物理合理

---

### 第 18 天：结果分析与验证

**学习目标**: 深入分析两连杆的动力学特性，验证能量守恒。

**具体活动**:

1. **角度-时间曲线分析** (30min)
   - 提取 $\theta_1(t)$ 和 $\theta_2(t)$
   - 绘制叠加图观察两杆耦合行为
   - 观察特征：
     - 是否出现拍频 (beat) 现象？
     - 运动是否呈现周期性/混沌特征？
   - 小角度近似：如果初始角度较小（如 $\theta_1(0) = 10^\circ$），对比近似解析解

2. **能量分析** (40min)
   - 在 COMSOL 中计算：
     - 动能 (Kinetic Energy)：`mbd.T_kin`
     - 势能 (Potential Energy)：`mbd.W_s`（应变能）+ 重力势能
   - 创建能量-时间曲线：
     - 总能量应守恒（无外力、无阻尼时）
     - 检查：总能量波动 < 初始总能量的 1%
   - 若能量不守恒，调整求解器设置

3. **关节反力分析** (20min)
   - 提取关节反力/力矩：
     - 关节 1 反力：`mbd.RFJ1_*` 变量
     - 关节 2 反力：`mbd.RFJ2_*` 变量
   - 绘制反力-时间曲线
   - 分析关节承受的最大载荷

4. **相图绘制** (20min)
   - 在 MATLAB 或 COMSOL 中绘制 $\theta_1$ vs $\dot{\theta}_1$
   - 相图特征：
     - 周期运动：闭合曲线
     - 混沌运动：复杂非重复轨迹

**MATLAB LiveLink 后处理脚本**:

```matlab
model = mphload('double_pendulum_base.mph');

% 提取结果
t = mphglobal(model, 't');
theta1 = mphglobal(model, 'comp1.mbd.theta_rm1');  % 关节 1 角度
theta2 = mphglobal(model, 'comp1.mbd.theta_rm2');  % 关节 2 角度
Ek = mphglobal(model, 'comp1.mbd.T_kin');           % 总动能
Ep = mphglobal(model, 'comp1.mbd.W_s');             % 势能

% 角度-时间曲线
figure;
subplot(2,1,1);
plot(t, theta1*180/pi, 'b-', 'LineWidth', 1.5); hold on;
plot(t, theta2*180/pi, 'r-', 'LineWidth', 1.5);
xlabel('Time (s)'); ylabel('Angle (deg)');
legend('Theta1', 'Theta2');
title('Double Pendulum Angles');
grid on;

% 能量曲线
subplot(2,1,2);
E_total = Ek + Ep;
plot(t, Ek, 'g-', 'LineWidth', 1.5); hold on;
plot(t, Ep, 'm-', 'LineWidth', 1.5);
plot(t, E_total, 'k-', 'LineWidth', 2);
xlabel('Time (s)'); ylabel('Energy (J)');
legend('Kinetic', 'Potential', 'Total');
title('Energy Evolution');
grid on;

% 检查能量守恒
energy_drift = (max(E_total) - min(E_total)) / mean(E_total);
fprintf('Energy drift: %.4f%%\n', energy_drift * 100);
```

**预期产出**:
- 角度-时间曲线图
- 能量分析图（含总能量守恒验证）
- 关节反力曲线
- 相图
- 能量漂移分析报告

**自检清单**:
- [ ] 成功提取了角度-时间曲线
- [ ] 验证了总能量守恒（漂移 < 1%）
- [ ] 能提取关节反力
- [ ] 绘制了相图

---

### 第 19 天：参数化研究

**学习目标**: 通过改变系统参数，深入理解两连杆机构的动力学行为。

**具体活动**:

1. **杆长比参数扫描** (40min)
   - 定义参数化扫描：杆长比 $r = L_2/L_1 = [0.2, 0.5, 0.8, 1.0, 1.5, 2.0]$
   - 保持 $L_1 + L_2 = 0.9$ m 不变
   - 对每个比值运行求解
   - 分析：杆长比如何影响振动频率和耦合行为？

2. **质量比参数扫描** (30min)
   - 扫描质量比 $m_2/m_1 = [0.1, 0.5, 1.0, 2.0, 5.0]$
   - 观察质量比对系统动力学的影响
   - 重点：能量传递效率的变化

3. **初始角度影响** (30min)
   - 扫描初始角度 $\theta_1(0) = [10^\circ, 30^\circ, 60^\circ, 90^\circ, 120^\circ]$
   - 分析非线性效应：
     - 小角度：接近线性的简谐运动
     - 大角度：明显的非线性行为
     - 观察：周期是否随振幅变化？（非线性特征）

4. **混沌行为初探 (可选)** (20min)
   - 在某些参数组合下，两连杆可能呈现混沌运动
   - 检查相图是否出现非重复轨迹
   - 对初始条件微小变化是否敏感

**预期产出**:
- 多组参数化扫描的结果
- 杆长比、质量比对系统行为的影响分析
- 线性 vs 非线性行为的对比
- 参数-行为关系图

**自检清单**:
- [ ] 完成了杆长比参数扫描
- [ ] 完成了质量比参数扫描
- [ ] 观察了初始角度对行为的影响
- [ ] 能区分线性和非线性行为

---

### 第 20 天：理论背景

**学习目标**: 深入学习多体动力学的理论背景，与 COMSOL 实现对应。

**具体活动**:

1. **拉格朗日力学回顾** (30min)
   - 拉格朗日方程：
     $$\frac{d}{dt}\left(\frac{\partial L}{\partial \dot{q}_i}\right) - \frac{\partial L}{\partial q_i} = Q_i$$
   - $L = T - V$（拉格朗日量 = 动能 - 势能）
   - 广义坐标 $q_i$，广义力 $Q_i$
   - 约束力通过拉格朗日乘子引入

2. **两连杆的拉格朗日方程推导** (40min)
   - 广义坐标：$\theta_1, \theta_2$
   - 动能：$T = \frac{1}{2}m_1v_1^2 + \frac{1}{2}I_1\dot{\theta}_1^2 + \frac{1}{2}m_2v_2^2 + \frac{1}{2}I_2\dot{\theta}_2^2$
   - 势能：$V = m_1g y_1 + m_2g y_2$
   - 导出运动方程（可用符号计算工具辅助）
   - COMSOL 如何数值求解这些方程？

3. **COMSOL 中的数值实现** (20min)
   - COMSOL 使用的增广拉格朗日公式
   - 拉格朗日乘子法处理约束
   - 查看 COMSOL 方程视图中的多体动力学方程

**推荐阅读**:

- [Featherstone, R. Rigid Body Dynamics Algorithms] 第 1-3 章
- [Goldstein, Classical Mechanics] 第 1-2 章（拉格朗日力学）
- 在线资源：两连杆拉格朗日方程的推导教程

**预期产出**:
- 两连杆拉格朗日方程的推导笔记
- 理解 COMSOL 中约束处理的数值方法
- 理论与 COMSOL 实现的对应关系

**自检清单**:
- [ ] 理解拉格朗日方程的基本形式
- [ ] 能写出两连杆的拉格朗日量
- [ ] 了解 COMSOL 如何处理约束
- [ ] 理解广义坐标和广义力的概念

---

### 第 21 天：周末总结与回顾

**学习目标**: 回顾本周内容，整理笔记，规划下周学习。

**具体活动**:

1. **本周回顾** (30min)
   - 逐天回顾第 15-20 天的学习内容
   - 检查自检清单完成情况
   - 重点回顾：刚体定义、铰链关节设置、能量验证、参数化分析

2. **模型与笔记整理** (40min)
   - 将模型归档到 `models/week03/`
   - 整理学习笔记到 `docs/`
   - 特别注意记录：
     - 刚体和关节的设置经验
     - 求解器的选择与优化
     - 能量守恒验证方法

3. **知识结构梳理** (30min)
   - 绘制本周知识点思维导图
   - 核心知识点：
     - Multibody Dynamics 模块结构
     - 刚体定义与属性
     - 铰链关节设置
     - 初始条件与求解器配置
     - 能量分析与验证
     - 拉格朗日力学

4. **预习下周内容** (20min)
   - 阅读 Week04.md 的每日计划
   - 了解曲柄滑块机构和 Prismatic Joint
   - 准备 MATLAB LiveLink 学习材料

5. **日志更新** (20min)
   - 更新 README.md 的学习日志
   - 本周 Git 提交

**本周交付物清单**:

- [ ] `models/week03/double_pendulum_base.mph` — 两连杆基准模型
- [ ] `models/week03/double_pendulum_param.mph` — 参数化研究模型
- [ ] `docs/week03_notes.md` — 本周学习笔记
- [ ] 角度-时间曲线图
- [ ] 能量分析图（证明能量守恒）
- [ ] 参数扫描结果图
- [ ] 相图
- [ ] 拉格朗日力学推导笔记 (`docs/lagrangian_double_pendulum.md`)
- [ ] MATLAB LiveLink 后处理脚本
- [ ] README.md 学习日志更新

**本周里程碑检查**:

| 检查项 | 完成情况 |
|--------|----------|
| 理解 Multibody Dynamics 接口结构 | 🟡 / 🟢 |
| 独立完成两连杆建模与求解 | 🟡 / 🟢 |
| 验证了能量守恒 | 🟡 / 🟢 |
| 完成了参数化研究 | 🟡 / 🟢 |
| 能提取关节反力 | 🟡 / 🟢 |
| 理解拉格朗日力学基础 | 🟡 / 🟢 |
| 会使用 MATLAB LiveLink 进行后处理 | 🟡 / 🟢 |

---

## 补充资源

- [COMSOL 案例：Double Pendulum](https://www.comsol.com/model/double-pendulum-74251)
- [COMSOL 博客：Modeling Multibody Systems](https://www.comsol.com/blogs/modeling-multibody-systems-with-comsol-multiphysics/)
- [COMSOL 博客：Joint Types in Multibody Dynamics](https://www.comsol.com/blogs/understanding-joint-types-in-the-multibody-dynamics-module/)
- [教材：Classical Mechanics (Goldstein) 第 1-2 章]
- [教材：Rigid Body Dynamics Algorithms (Featherstone)]

---

## 常见问题

**Q: 铰链关节位置/轴向错误导致运动不在预期平面内**
A: 仔细检查关节的 `Coordinate System` 设置。可以添加 Point 或 Work Plane 辅助定位。

**Q: 求解器报错 "Dependent equations"**
A: 可能是某个关节约束了已经约束的自由度。检查各关节的自由度设置是否冲突。

**Q: 模型求解速度很慢**
A: 对于多体系统，时间步长自适应算法可能过度细化。尝试使用 Generalized-alpha 求解器，增大容许时间步长。

**Q: 能量不守恒（漂移 > 1%）**
A: 减小容差设置、使用更高效的求解器、检查阻尼设置。纯无阻尼系统应使用 Gelerkin-alpha 并设置数值阻尼为零。
