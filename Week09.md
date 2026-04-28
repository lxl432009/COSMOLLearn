# 第 9 周：流-固耦合 (FSI) 入门

> **阶段**: D — 耦合场分析与自动化
> **时间**: 第 57-63 天
> **目标**: 掌握流-固耦合 (Fluid-Structure Interaction) 仿真的基本方法。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 57 天 | 流体力学基础与 FSI 概述 | 流体守恒方程、CFD 基础、FSI 耦合策略 | 1.5h |
| 第 58 天 | 单向 FSI：流场→结构 | 流场对结构的压力载荷分析 | 2h |
| 第 59 天 | 双向 FSI 基础 | 完全耦合的 FSI 分析 | 2h |
| 第 60 天 | 涡激振动 (VIV) | 圆柱绕流 VIV 仿真 | 2h |
| 第 61 天 | 流道中的柔性结构 | 柔性梁/板在流道中的变形 | 2h |
| 第 62 天 | MATLAB LiveLink FSI 批处理 | 自动化 FSI 参数扫描 | 2h |
| 第 63 天 | 周末总结 + 阶段 D 回顾 | 回顾、阶段 D 总结 | 3h |

---

## 每日详细计划

### 第 57 天：流体力学基础与 FSI 概述

**学习目标**: 了解 FSI 的基本理论和 COMSOL 中的实现方式。

**具体活动**:

1. **流体力学基础** (30min)
   - Navier-Stokes 方程：
     - 连续性方程：$\nabla \cdot \mathbf{u} = 0$（不可压）
     - 动量方程：$\rho(\partial\mathbf{u}/\partial t + \mathbf{u}\cdot\nabla\mathbf{u}) = -\nabla p + \mu\nabla^2\mathbf{u} + \mathbf{f}$
   - 层流 vs 湍流：$Re = \rho U L / \mu$
   - 边界层概念

2. **FSI 耦合方法** (30min)
   - 单向耦合：流体压力 → 结构变形（结构不反馈流场）
   - 双向耦合：流体 ↔ 结构（相互影响）
     - 显式耦合：每个时间步交替求解流体和结构
     - 隐式耦合：每个时间步迭代直至收敛
   - ALE (Arbitrary Lagrangian-Eulerian) 方法：
     - 网格变形跟随结构运动
     - 需要 Moving Mesh

3. **COMSOL FSI 接口** (30min)
   - `Fluid-Structure Interaction` 多物理场接口
     - 自动添加：流体、固体、移动网格、耦合
   - 物理场节点：
     - `Laminar Flow` (spf) 或 `Turbulent Flow`
     - `Solid Mechanics` (solid)
     - `Moving Mesh` (ale)
     - `Fluid-Structure Interaction` 耦合

**预期产出**:
- FSI 理论学习笔记
- 理解 COMSOL FSI 接口的结构

**自检清单**:
- [ ] 了解 Navier-Stokes 方程
- [ ] 区分单向/双向耦合
- [ ] 了解 ALE 方法的概念
- [ ] 了解 COMSOL FSI 接口结构

---

### 第 58 天：单向 FSI

**学习目标**: 实现单向流-固耦合：流体压力加载到结构上。

**具体活动**:

1. **模型建立** (30min)
   - 新建模型：选择 `Fluid-Structure Interaction` 多物理场
   - 几何：包含流体域和固体域
     - 流体域：矩形流道 $1.0 \times 0.2$ m
     - 固体域：内部挡板/障碍物
   - 研究类型：`Stationary`（稳态）

2. **边界条件** (30min)
   - 流体：
     - 入口：充分发展流或均匀流速 $U_{in} = 0.1$ m/s
     - 出口：压力 $p = 0$
     - 壁面：无滑移 (No Slip)
   - 结构：
     - 挡板根部：Fixed Constraint
     - 其他面：FSI 接口自动加载流体压力

3. **单向耦合设置** (20min)
   - 顺序求解：先流体 → 再结构
   - 或使用默认的全耦合求解（但迭代次数少）

4. **结果分析** (30min)
   - 流场：速度分布、压力分布
   - 结构：挡板变形、应力分布
   - 手动计算流体压力载荷，与 COMSOL 结果对比

**预期产出**:
- `models/week09/one_way_fsi.mph`
- 流场和结构响应结果

**自检清单**:
- [ ] 建立了 FSI 几何和物理场
- [ ] 流体边界条件正确
- [ ] 结构边界条件正确
- [ ] 分析了流场和结构响应

---

### 第 59 天：双向 FSI

**学习目标**: 实现完全耦合的双向流-固耦合分析。

**具体活动**:

1. **模型建立** (30min)
   - 几何：流道中的柔性挡板
     - 流体域：$1.0 \times 0.3$ m
     - 固体域（挡板）：$0.1 \times 0.01$ m
   - 物理场：FSI 多物理场接口
   - 研究：`Time Dependent`（瞬态 FSI 通常需要瞬态求解）

2. **网格设置** (20min)
   - 流体域使用自由三角形 + 边界层网格
   - 固体域使用自由三角形网格
   - 注意：FSI 对网格质量要求高，尤其在流固交界面

3. **求解设置** (30min)
   - 时间范围：$[0, 5]$ s
   - 步长：$0.01$ s
   - 求解器：默认 FSI 求解器（分离式）
     - 流体：PARDISO 或 MUMPS
     - 结构：PARDISO
     - 耦合迭代：建议 2-5 次/时间步
   - 如果收敛困难：
     - 减小时间步长
     - 增加耦合迭代次数
     - 使用 Aitken 松弛

4. **结果分析** (30min)
   - 挡板振动位移-时间曲线
   - 流场速度/压力分布动画
   - 流固交界面的压力和变形关系

**预期产出**:
- `models/week09/two_way_fsi.mph`
- 挡板振动曲线
- 流场与结构耦合动画

**自检清单**:
- [ ] 建立了双向 FSI 模型
- [ ] 网格和求解器设置合理
- [ ] 模型成功求解
- [ ] 分析了耦合振动行为

---

### 第 60 天：涡激振动 (VIV)

**学习目标**: 仿真经典的圆柱绕流涡激振动问题。

**具体活动**:

1. **理论基础** (20min)
   - 涡激振动 (Vortex-Induced Vibration)
   - Strouhal 数：$St = f_s D / U$（约 0.2 对圆柱）
   - 锁定 (Lock-in) 现象：涡脱落频率接近结构固有频率时
   - 雷诺数范围对涡脱落形态的影响

2. **模型建立** (40min)
   - 几何：
     - 流体域：$8D \times 4D$ 矩形，圆柱位于中心稍前位置
     - 圆柱半径 $D = 0.01$ m
     - 弹性支撑圆柱（质量-弹簧-阻尼器系统）
   - 物理场：FSI
   - 研究：`Time Dependent`
   - 求解时间：覆盖多个涡脱落周期

3. **边界条件** (20min)
   - 入口：均匀流速 $U = 1$ m/s
   - 出口：压力 0 / 防止回流
   - 上下壁面：滑移 (Slip) 或对称

4. **结果分析** (30min)
   - 涡脱落频率（升力频率）
   - 圆柱振动位移和频率
   - 锁定效应验证：
     - 如果 $f_{vortex} \approx f_{structure}$，发生锁定
     - 锁定时的振幅显著增大

**预期产出**:
- `models/week09/viv_cylinder.mph` — VIV 模型（或简化版）
- 涡脱落可视化（涡量图）
- 振动位移-时间曲线

**自检清单**:
- [ ] 建立了圆柱绕流 VIV 模型
- [ ] 求解了涡脱落与振动
- [ ] 分析了锁定现象
- [ ] 理解了 VIV 的基本规律

---

### 第 61 天：流道中的柔性结构

**学习目标**: 模拟流道中的柔性梁/板的流致振动。

**具体活动**:

1. **模型设计** (30min)
   - 几何：流道中的悬臂柔性梁
     - 流道：$2.0 \times 0.5$ m
     - 柔性梁：$0.3 \times 0.01$ m，固定在流道底部
   - 物理场：FSI + 移动网格
   - 研究：`Time Dependent`

2. **参数设置** (20min)
   - 扫描流体入口速度：$U = [0.05, 0.1, 0.2, 0.5]$ m/s
   - 扫描材料弹性模量：$E = [1e6, 1e7, 1e8]$ Pa（柔性材料）

3. **结果分析** (30min)
   - 梁尖端的位移-时间曲线
   - 流场速度分布（尤其关注梁附近的流场变化）
   - 不同流速下的振动模式

4. **稳定性分析** (20min)
   - Flutter / Divergence 现象
   - 临界流速的识别

**预期产出**:
- `models/week09/flexible_beam_fsi.mph`
- 流速-振幅关系曲线

**自检清单**:
- [ ] 柔性梁 FSI 模型建立成功
- [ ] 分析了不同流速下的振动响应
- [ ] 识别了临界流速
- [ ] 理解了流致振动的基本特性

---

### 第 62 天：MATLAB LiveLink FSI 批处理

**学习目标**: 使用 MATLAB LiveLink 对 FSI 问题进行批处理。

**具体活动**:

1. **流速参数扫描** (40min)

   ```matlab
   model = mphload('two_way_fsi.mph');
   
   U_values = [0.05, 0.1, 0.15, 0.2, 0.25, 0.3];
   amplitudes = zeros(size(U_values));
   
   for i = 1:length(U_values)
       model.param.set('U_in', num2str(U_values(i)));
       model.study('std1').run;
       
       % 提取挡板尖端位移
       t = mphglobal(model, 't');
       u_tip = mphglobal(model, 'comp1.u');  % 挡板顶端位移
       
       % 提取稳态振动幅值
       steady_idx = t > 0.7 * max(t);
       amplitudes(i) = max(abs(u_tip(steady_idx)));
       
       fprintf('U = %.3f m/s, Amplitude = %.6f m\n', U_values(i), amplitudes(i));
   end
   
   figure;
   plot(U_values, amplitudes, 'b-o', 'LineWidth', 2);
   xlabel('Inlet Velocity (m/s)'); ylabel('Vibration Amplitude (m)');
   title('Flow-Induced Vibration Amplitude');
   grid on;
   ```

2. **材料参数扫描** (30min)
   - 扫描结构材料弹性模量
   - 分析材料刚度对 FSI 响应的影响

3. **结果后处理与报告生成** (40min)
   - 自动生成 FSI 分析报告
   - 提取关键指标表格
   - 生成对比图

**预期产出**:
- `scripts/fsi_batch_analysis.m`
- FSI 参数扫描结果

**自检清单**:
- [ ] 完成了流速参数扫描
- [ ] 完成了材料参数扫描
- [ ] 自动生成了报告
- [ ] 总结了 FSI 参数影响规律

---

### 第 63 天：阶段 D 总结

**学习目标**: 全面回顾阶段 D（第 8-9 周）内容。

**具体活动**:

1. **阶段 D 知识回顾** (40min)
   - [ ] 热传导理论和热边界条件
   - [ ] 热-结构耦合（单向/双向）
   - [ ] 温度对结构模态的影响
   - [ ] 多体系统中的热效应
   - [ ] 流体力学基础
   - [ ] 单向/双向 FSI
   - [ ] 涡激振动
   - [ ] MATLAB/Python 批量耦合分析

2. **综合练习** (60min)
   - 选择一个综合性的热-流-固耦合问题：
     - 选项 A：热流道中的柔性挡板（热+流体+结构）
     - 选项 B：考虑热效应的管流 FSI
     - 选项 C：设计自己的多物理场耦合问题
   - 要求：完整的三场耦合模型 + 参数化分析 + 报告

3. **阶段总结文档** (30min)
   - 撰写阶段 D 总结
   - 整理多物理场耦合的最佳实践

4. **预习阶段 E** (20min)
   - 阅读 Week10-11 的每日计划
   - 了解参数扫描和灵敏度分析方法

**阶段 D 交付物清单**:

- [ ] `models/week09/one_way_fsi.mph`
- [ ] `models/week09/two_way_fsi.mph`
- [ ] `models/week09/viv_cylinder.mph`
- [ ] `models/week09/flexible_beam_fsi.mph`
- [ ] `scripts/fsi_batch_analysis.m`
- [ ] `docs/phaseD_summary.md`
- [ ] 综合练习成果
- [ ] README.md 日志更新
