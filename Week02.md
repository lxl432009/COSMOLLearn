# 第 2 周：简支梁模态分析与瞬态响应

> **阶段**: A — 基础认知与工作流熟悉
> **时间**: 第 8-14 天
> **目标**: 完成简支梁的模态分析和受迫振动瞬态分析，深入理解结构动力学基本概念。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 8 天 | 模态分析理论 | 特征频率、振型、模态叠加原理 | 1.5h |
| 第 9 天 | 简支梁模态分析 (1) | 建模、特征频率求解、振型可视化 | 2h |
| 第 10 天 | 简支梁模态分析 (2) | 参数化：改变长细比、材料对频率的影响 | 2h |
| 第 11 天 | 受迫振动瞬态分析 (1) | 简谐载荷下的时域响应 | 2h |
| 第 12 天 | 受迫振动瞬态分析 (2) | 频响分析、共振验证 | 2h |
| 第 13 天 | 理论深化 | 动力学教材阅读：模态分析理论 | 1.5h |
| 第 14 天 | 周末总结 | 回顾、笔记整理、规划下周 | 2h |

---

## 每日详细计划

### 第 8 天：模态分析理论基础

**学习目标**: 理解模态分析的基本概念，为 COMSOL 操作提供理论支撑。

**具体活动**:

1. **理论学习** (45min)
   - 模态分析核心概念：
     - 特征值问题：$(K - \omega^2 M)\phi = 0$
     - 固有频率 (Natural Frequency) $f_n = \omega_n/2\pi$
     - 振型 (Mode Shape) $\phi_n$
     - 模态叠加原理 (Mode Superposition)
   - 简支梁的理论公式：
     - 弯曲固有频率：$\omega_n = (n\pi)^2\sqrt{EI/(\rho A L^4)}$
     - 其中 $I = bh^3/12$ 为截面惯性矩
   - 模态参与因子 (Modal Participation Factor)

2. **COMSOL 中的 Eigenfrequency 研究** (30min)
   - 研究类型介绍：
     - `Eigenfrequency` — 求解特征频率
     - `Eigenvalue` — 求解特征值
     - `Frequency Domain` — 频域响应
   - 求解器设置：
     - 所需特征频率数量
     - 搜索范围（如 $[0, 1000]$ Hz）
     - 位移缩放 (Displacement Scaling)

3. **预习模型构建步骤** (15min)
   - 阅读 COMSOL Model Library 中的相关案例：
     - `Structural Mechanics → Beam → Eigenfrequency Analysis of a Beam`
   - 了解案例的建模思路和关键设置

**预期产出**:
- 模态分析理论学习笔记
- 理解固有频率、振型的物理意义
- 了解 COMSOL 中 Eigenfrequency 研究的设置

**自检清单**:
- [ ] 理解特征值方程 $(K - \omega^2 M)\phi = 0$
- [ ] 能计算简支梁的固有频率理论值
- [ ] 了解模态叠加原理
- [ ] 知道 Eigenfrequency 和 Frequency Domain 研究的区别

---

### 第 9 天：简支梁模态分析 (1)

**学习目标**: 在 COMSOL 中建立简支梁模型，完成模态分析并可视化振型。

**具体活动**:

1. **模型构建** (40min)
   - 新建 3D 模型，添加 `Solid Mechanics` 物理场
   - 选择研究：`Eigenfrequency`
   - 几何参数：
     - 长度 $L = 1.0$ m，宽度 $b = 0.05$ m，高度 $h = 0.02$ m
     - 长细比 $L/h = 50$，满足 Euler-Bernoulli 梁假设
   - 材料：`Structural Steel`
     - $E = 200$ GPa, $\rho = 7850$ kg/m³, $\nu = 0.3$
   - 边界条件：
     - 一端：`Prescribed Displacement` — $u=0, v=0, w=0$（铰支）
     - 另一端：`Prescribed Displacement` — $u=0, w=0$（滑动铰支）
     - 注意：简支梁的轴端 $u$ 约束防止刚体运动

2. **求解设置** (20min)
   - 设置特征频率数量：`Desired number of eigenfrequencies`: 6
   - 搜索范围：`Search for frequencies around`: 0 Hz
   - 网格：`Free Tetrahedral`，Normal 或 Fine 尺寸

3. **振型可视化** (30min)
   - 创建 `Results → 3D Plot Group`
   - 添加 `Multislice` 显示变形
   - 绘制前 3 阶弯曲振型
   - 使用 `Animation` 功能展示振型动态

4. **与理论值对比** (20min)
   - 根据公式计算前 3 阶固有频率：
     $$f_n = \frac{(n\pi)^2}{2\pi L^2}\sqrt{\frac{EI}{\rho A}}$$
   - 与 COMSOL 结果对比，计算误差
   - 若误差 > 2%，检查网格密度和材料参数

**检查表**:

```matlab
% 理论计算
E = 200e9; rho = 7850; nu = 0.3;
L = 1.0; b = 0.05; h = 0.02;
I = b*h^3/12; A = b*h;
n = 1:3;
f_analytic = (n.*pi).^2 / (2*pi*L^2) * sqrt(E*I/(rho*A));
disp('Theoretical natural frequencies (Hz):');
disp(f_analytic');
```

**预期产出**:
- `models/week02/beam_eigen.mph` 模型文件
- 前 3 阶振型动画/截图
- 理论值与仿真值对比表

**自检清单**:
- [ ] 能正确设置简支梁的边界条件
- [ ] 能求解特征频率并可视化振型
- [ ] 理解铰支与固支的区别
- [ ] 完成与理论值的对比验证

---

### 第 10 天：简支梁模态分析 (2) — 参数化研究

**学习目标**: 通过参数化扫描研究几何参数和材料参数对固有频率的影响。

**具体活动**:

1. **几何参数扫描** (40min)
   - 在 Global Definitions 中定义参数：
     ```
     L = 1.0   [m]   梁长
     h = 0.02  [m]   梁高
     b = 0.05  [m]   梁宽
     ```
   - 扫描参数 1：梁长 $L = [0.5, 0.75, 1.0, 1.25, 1.5]$ m
   - 绘制固有频率-梁长关系曲线
   - 验证 $f_n \propto 1/L^2$ 的理论关系

2. **材料参数扫描** (30min)
   - 扫描参数 2：杨氏模量 $E = [70, 100, 150, 200, 210]$ GPa
     - 覆盖铝合金到钢材范围
   - 绘制固有频率-杨氏模量关系曲线
   - 验证 $f_n \propto \sqrt{E}$ 的理论关系

3. **双参数扫描 (可选)** (30min)
   - 使用嵌套扫描同时扫描 $L$ 和 $h$
   - 创建频率值的三维曲面图
   - 分析截面尺寸对频率的影响

4. **振型随参数变化** (20min)
   - 观察不同长细比下振型的变化
   - 检查是否出现扭转模态或局部模态

**预期产出**:
- 参数化扫描的多组结果
- 固有频率 vs 梁长、杨氏模量的曲线图
- 验证理论缩放关系

**自检清单**:
- [ ] 能进行多参数嵌套扫描
- [ ] 能绘制参数化扫描结果曲线
- [ ] 验证了 $f_n \propto 1/L^2$ 和 $f_n \propto \sqrt{E}$
- [ ] 理解材料属性和几何对动力特性的影响

---

### 第 11 天：受迫振动瞬态分析 (1)

**学习目标**: 对简支梁施加简谐载荷，进行时域瞬态分析。

**具体活动**:

1. **模型准备** (20min)
   - 从第 9 天的模态分析模型复制
   - 新建一个 Study：`Time Dependent`
   - 保存为 `beam_transient.mph`

2. **载荷设置** (30min)
   - 在梁中点施加集中力：
     - `Point Load`：选择梁中点
     - 载荷类型：`Force`
     - 力表达式：$F(t) = F_0 \sin(2\pi f_d t)$
   - 设置：
     - $F_0 = 100$ N（幅值）
     - $f_d = 20$ Hz（驱动频率，接近第一阶固有频率 $f_1$）

3. **阻尼设置** (20min)
   - 添加阻尼：
     - `Solid Mechanics → Damping`
     - 选择 `Rayleigh Damping`
     - 设置 $\alpha = 0.5$（质量比例阻尼系数）
     - 设置 $\beta = 2\times 10^{-5}$（刚度比例阻尼系数）
   - 或使用 `Isotropic Loss Factor` $\eta = 0.01$

4. **求解设置** (20min)
   - 时间范围：$[0, 2]$ s（覆盖多个周期）
   - 步长：$\Delta t = 0.001$ s（至少 20 步/周期）
   - 求解器：`BDF`，最大阶数 2
   - 输出时间步：存储每个时间步的结果

5. **结果提取** (20min)
   - 绘制梁中点的位移-时间曲线
   - 观察起始阶段的瞬态响应和稳态响应
   - 对比激励频率与响应频率

**预期产出**:
- `beam_transient.mph` 模型
- 梁中点位移-时间曲线（显示瞬态+稳态）
- 理解受迫振动的基本特征

**自检清单**:
- [ ] 会设置时变载荷（简谐激励）
- [ ] 理解 Rayleigh 阻尼的设置方法
- [ ] 能提取特定点的时域响应
- [ ] 能区分瞬态响应和稳态响应

---

### 第 12 天：受迫振动瞬态分析 (2) — 共振验证

**学习目标**: 通过扫描激励频率验证共振现象，并与模态分析结果对比。

**具体活动**:

1. **频率扫描设置** (30min)
   - 使用 `Parametric Sweep` 扫描驱动频率
   - 扫描范围：$f_d = [5, 10, 15, 20, 25, 30, 35, 40, 45, 50]$ Hz
   - 确保覆盖第 1-2 阶固有频率

2. **扫描运行与结果提取** (40min)
   - 对每个频率值运行瞬态分析
   - 提取稳态阶段的响应幅值（取最后 1/3 时间段的振幅均值）
   - 绘制频响曲线：幅值 vs 激励频率

3. **共振验证** (30min)
   - 在第 9 天的模态分析结果中记录前 2 阶固有频率：
     - $f_1 \approx$ \_\_\_\_ Hz
     - $f_2 \approx$ \_\_\_\_ Hz
   - 观察频响曲线的峰值位置
   - 峰值频率是否与 $f_1, f_2$ 基本一致？

4. **不同阻尼水平的比较** (20min)
   - 在 3 种不同阻尼下重复频率扫描
   - 绘制叠加频响曲线
   - 观察阻尼对共振幅值和带宽的影响

**MATLAB LiveLink 频率扫描脚本**:

```matlab
model = mphload('beam_transient.mph');

frequencies = 5:5:50;
amps = zeros(size(frequencies));

for i = 1:length(frequencies)
    model.param.set('fd', num2str(frequencies(i)));
    model.study('std1').run;
    
    % 提取稳态响应幅值
    t = mphglobal(model, 't');
    w = mphglobal(model, 'comp1.w');  % 梁中点 z 方向位移
    steady_idx = t > 0.7 * max(t);
    amps(i) = max(abs(w(steady_idx)));
end

% 绘制频响曲线
figure;
plot(frequencies, amps, 'b-o', 'LineWidth', 2);
xlabel('Excitation Frequency (Hz)');
ylabel('Steady Amplitude (m)');
title('Frequency Response Function');
grid on;
```

**预期产出**:
- 频响曲线（幅值 vs 频率）
- 共振频率与模态分析结果对比
- 理解阻尼对共振的影响

**自检清单**:
- [ ] 能通过瞬态分析构建频响曲线
- [ ] 验证了共振频率与固有频率的关系
- [ ] 理解阻尼对幅值和带宽的影响
- [ ] 会使用 MATLAB LiveLink 进行批处理

---

### 第 13 天：理论深化

**学习目标**: 系统阅读动力学和 FEM 教材，将理论与实践对应。

**具体活动**:

1. **动力学教材阅读** (45min)
   - 重点阅读章节（根据你选择的教材）：
     - **单自由度系统**: 自由振动、受迫振动、阻尼效应
     - **多自由度系统**: 特征值问题、模态正交性
     - **连续体振动**: 梁的横向振动（Euler-Bernoulli / Timoshenko）
   - 重点关注 COMSOL 中使用到的理论

2. **COMSOL 结果与理论对应** (30min)
   - 回顾第 11-12 天的仿真结果
   - 确认仿真结果与理论的定性一致性
   - 记录不一致之处并分析原因

3. **阅读 Euler-Bernoulli vs Timoshenko 梁理论** (15min)
   - 了解两种梁理论的区别
   - COMSOL 中如何选择梁理论：
     - `Solid Mechanics` 使用完整 3D 弹性理论
     - `Beam` 接口可选择 EB 或 Timoshenko 理论

**预期产出**:
- 动力学理论阅读笔记
- COMSOL 仿真结果与理论的对应对照表

**自检清单**:
- [ ] 完成建议的理论阅读
- [ ] 能用理论解释仿真中观察到的现象
- [ ] 了解 Euler-Bernoulli 和 Timoshenko 梁的区别

---

### 第 14 天：周末总结与回顾

**学习目标**: 回顾本周内容，整理模型和笔记，规划下周学习。

**具体活动**:

1. **本周回顾** (30min)
   - 逐天回顾第 8-13 天的学习内容
   - 检查自检清单完成情况
   - 重点回顾：模态分析流程、受迫振动分析、共振验证

2. **模型与笔记整理** (40min)
   - 将模型文件归档到 `models/week02/`
   - 整理学习笔记到 `docs/`
   - 完善 `docs/troubleshooting.md`

3. **知识结构梳理** (30min)
   - 绘制本周知识点的思维导图
   - 核心知识点：
     - 模态分析（理论 + COMSOL 操作）
     - 受迫振动（简谐激励、瞬态分析）
     - 频响分析
     - 阻尼建模
     - MATLAB LiveLink 批处理

4. **预习下周内容** (20min)
   - 阅读 Week03.md 的每日计划
   - 了解多体动力学的基本概念
   - 准备相关参考材料

5. **日志更新** (20min)
   - 更新 README.md 的学习日志
   - 添加本周的 Git 提交

**本周交付物清单**:

- [ ] `models/week02/beam_eigen.mph` — 简支梁模态分析
- [ ] `models/week02/beam_transient.mph` — 受迫振动瞬态分析
- [ ] `docs/week02_notes.md` — 本周学习笔记
- [ ] 频响曲线图
- [ ] 参数化扫描结果
- [ ] 模态振型动画
- [ ] README.md 学习日志更新

**本周里程碑检查**:

| 检查项 | 完成情况 |
|--------|----------|
| 独立完成简支梁模态分析 | 🟡 / 🟢 |
| 对比验证了固有频率理论值 | 🟡 / 🟢 |
| 完成了受迫振动瞬态分析 | 🟡 / 🟢 |
| 通过频率扫描验证了共振 | 🟡 / 🟢 |
| 了解了阻尼对响应的影响 | 🟡 / 🟢 |
| 掌握了 MATLAB LiveLink 批处理基础 | 🟡 / 🟢 |
| 完成了理论阅读 | 🟡 / 🟢 |

---

## 补充资源

- [COMSOL 案例：Eigenfrequency Analysis of a Beam](https://www.comsol.com/model/eigenfrequency-analysis-of-a-beam-114)
- [COMSOL 博客：How to Perform a Frequency Response Analysis](https://www.comsol.com/blogs/how-to-perform-a-frequency-response-analysis-with-comsol-multiphysics/)
- [教材：Mechanical Vibrations (Rao) 第 5-6 章]
- [教材：有限元方法基础教程 (Logan) 第 12 章 结构动力学]
- [MIT OCW: Mechanical Vibrations](https://ocw.mit.edu/courses/2-003sc-engineering-dynamics-fall-2011/)

---

## 常见问题

**Q: 特征频率求解结果出现刚体模态（频率接近 0）**
A: 这意味着模型约束不足。检查是否有未约束的自由度。简支梁应在两端约束横向位移和一个轴向位移（防止刚体平移）。

**Q: 瞬态分析结果发散**
A: 可能原因：时间步长过大、阻尼过小、载荷过大。尝试减小步长或增加阻尼。

**Q: 频响曲线峰值不明显**
A: 阻尼可能过大，或频率扫描的步长不够细。在共振频率附近加密扫描点。
