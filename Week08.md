# 第 8 周：热-结构耦合分析

> **阶段**: D — 耦合场分析与自动化
> **时间**: 第 50-56 天
> **目标**: 掌握热-结构耦合分析的完整流程，理解温度场对结构动力学特性的影响。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 50 天 | 热传导理论 | 热传导方程、边界条件、热-结构耦合类型 | 1.5h |
| 第 51 天 | 稳态热-结构耦合 | 稳态热源下的热应力和变形 | 2h |
| 第 52 天 | 瞬态热-结构耦合 | 时变热载荷下的热响应 | 2h |
| 第 53 天 | 温度对频率的影响 | 热-结构耦合模态分析 | 2h |
| 第 54 天 | 多体系统中的热效应 | 热膨胀引起的多体系统行为变化 | 2h |
| 第 55 天 | MATLAB LiveLink 批量热分析 | 自动化热-结构参数扫描 | 2h |
| 第 56 天 | 周末总结 | 回顾、笔记整理、规划下周 | 2h |

---

## 每日详细计划

### 第 50 天：热传导理论与热-结构耦合概述

**学习目标**: 理解热传导基本理论和 COMSOL 中的热-结构耦合实现方式。

**具体活动**:

1. **热传导基础** (30min)
   - 热传导方程：$\rho C_p \frac{\partial T}{\partial t} = \nabla \cdot (k\nabla T) + Q$
   - 热边界条件：
     - 固定温度 (Temperature)：$T = T_0$
     - 热通量 (Heat Flux)：$-k\nabla T \cdot \hat{n} = q$
     - 对流 (Convective)：$-k\nabla T \cdot \hat{n} = h(T - T_{ext})$
     - 辐射 (Radiation)：$-k\nabla T \cdot \hat{n} = \epsilon\sigma(T^4 - T_{amb}^4)$

2. **热-结构耦合类型** (30min)
   - 单向耦合（顺序耦合）：
     - 温度场 → 结构场（热膨胀 → 应力/变形）
     - 结构场不反馈影响温度场
     - 计算量小，适用于大多数工程问题
   - 双向耦合（完全耦合）：
     - 温度场 ↔ 结构场（相互影响）
     - 需要考虑塑性热生成、接触摩擦热等
     - 计算量大，但更精确

3. **COMSOL 耦合设置** (30min)
   - `Multiphysics` 节点下的预定义耦合：
     - `Thermal Expansion`：热膨胀耦合（最常用）
     - `Thermal Stress`：热应力
     - `Joule Heating`：焦耳热（电流热效应）
   - 添加 `Heat Transfer in Solids` 物理场
   - 在 `Solid Mechanics` 中添加 `Thermal Expansion` 子节点

**预期产出**:
- 热传导理论学习笔记
- 理解单向/双向耦合的区别和适用场景
- 了解 COMSOL 中热-结构耦合的节点类型

**自检清单**:
- [ ] 理解热传导方程和各边界条件
- [ ] 区分单向和双向耦合
- [ ] 了解 COMSOL 中 Thermal Expansion 耦合

---

### 第 51 天：稳态热-结构耦合

**学习目标**: 建立并求解一个简单的稳态热-结构耦合问题。

**具体活动**:

1. **模型建立** (30min)
   - 维度：`3D`
   - 物理场：`Solid Mechanics` + `Heat Transfer in Solids`
   - 耦合：`Multiphysics → Thermal Expansion`
   - 研究类型：
     - 需要两个研究：稳态热 + 结构分析
     - 或直接使用 `Stationary` 包含两个物理场
   - 几何：简单的悬臂梁 $1.0 \times 0.05 \times 0.02$ m

2. **材料与边界条件** (30min)
   - 材料：`Structural Steel`（需包含热属性）
     - 热导率 $k$、比热容 $C_p$、热膨胀系数 $\alpha$
   - 热边界条件：
     - 梁根部：$T = 300$ K（环境温度）
     - 梁自由端：施加 $q = 10^4$ W/m² 的热通量
     - 其他面：热绝缘 (Thermal Insulation)
   - 结构边界条件：
     - 梁根部：`Fixed Constraint`
     - 添加 `Thermal Expansion` 子节点

3. **求解** (20min)
   - 运行 `Stationary` 研究
   - 稳态求解温度分布和热应力

4. **结果分析** (30min)
   - 温度分布云图（等温线）
   - 热应力分布（von Mises stress）
   - 热变形（叠加显示原形状和变形形状）
   - 梁自由端的热位移
   - 与理论值对比：
     - 自由端热伸长：$\Delta L = \alpha \cdot L \cdot \Delta T$

**理论验证**:

```matlab
alpha = 12e-6;  % 钢的热膨胀系数
L = 1.0;         % 梁长
dT = 50;         % 平均温升（近似）
delta_L = alpha * L * dT;
fprintf('Theoretical thermal expansion: %.6f m\n', delta_L);
```

**预期产出**:
- `models/week08/thermal_beam.mph` — 热-结构耦合模型
- 温度分布图、热应力图、热变形图

**自检清单**:
- [ ] 成功添加了两个物理场及其耦合
- [ ] 研究了类型选择正确
- [ ] 热和结构边界条件合理
- [ ] 与理论值对比验证

---

### 第 52 天：瞬态热-结构耦合

**学习目标**: 求解时变热载荷下的瞬态热-结构响应。

**具体活动**:

1. **模型设置** (30min)
   - 使用第 51 天的模型
   - 将研究改为 `Time Dependent`
   - 热边界条件改为瞬态：$q(t) = q_0 \cdot H(t)$（阶跃热通量）
   - 时间范围：$[0, 100]$ s

2. **求解** (20min)
   - 求解瞬态耦合问题
   - 监控求解进度

3. **结果分析：热响应** (30min)
   - 不同时间点的温度分布动画
   - 特定点温度-时间曲线（梁根部、中部、自由端）
   - 热扩散的时间尺度分析

4. **结果分析：结构响应** (30min)
   - 自由端热位移-时间曲线
   - 热应力-时间曲线
   - 热响应滞后 vs 结构响应
   - 分析：热扩散时间常数和结构响应时间常数的关系

**预期产出**:
- `models/week08/thermal_beam_transient.mph`
- 温度传播动画
- 热位移-时间曲线

**自检清单**:
- [ ] 成功求解瞬态热-结构耦合
- [ ] 提取了温度-时间和位移-时间曲线
- [ ] 理解了热扩散的时间尺度
- [ ] 分析了热-结构响应的时间关系

---

### 第 53 天：温度对固有频率的影响

**学习目标**: 研究温度变化对结构模态特性的影响。

**具体活动**:

1. **模型设置** (30min)
   - 结合模态分析和热分析：
     - 先求解稳态温度场（不同温度水平）
     - 再基于温度场求解特征频率
   - 需要两个步骤：
     - Step 1: `Stationary` — 求解温度场
     - Step 2: `Eigenfrequency` — 在温度场基础上求解

2. **参数化温度扫描** (40min)
   - 扫描热源强度或边界温度：
     - $T_{root} = [300, 350, 400, 450, 500]$ K
   - 对每个温度水平求解前 3 阶固有频率
   - 绘制固有频率-温度曲线

3. **结果分析** (30min)
   - 固有频率如何随温度变化？（通常降低，因热应力导致刚度下降）
   - 不同阶模态的灵敏度是否相同？
   - 分析：
     - 热应力引起的几何刚度变化
     - 材料属性随温度的变化（$E(T)$）

**MATLAB 脚本**:

```matlab
model = mphload('thermal_beam.mph');

T_root = 300:50:500;
frequencies = zeros(length(T_root), 3);

for i = 1:length(T_root)
    model.param.set('T_root', num2str(T_root(i)));
    model.study('std1').run;     % 稳态热
    model.study('std2').run;     % 特征频率
    
    % 提取前 3 阶
    f = mphglobal(model, 'comp1.solid.freq');
    frequencies(i,:) = f(1:3)';
end

figure;
plot(T_root, frequencies, 'LineWidth', 2);
xlabel('Temperature (K)'); ylabel('Frequency (Hz)');
legend('Mode 1', 'Mode 2', 'Mode 3');
title('Temperature Effect on Natural Frequencies');
grid on;
```

**预期产出**:
- `models/week08/thermal_modal_analysis.mph`
- 固有频率-温度曲线
- 热-结构-模态耦合分析报告

**自检清单**:
- [ ] 设置了顺序耦合研究（热→模态）
- [ ] 完成了温度参数扫描
- [ ] 提取了固有频率-温度曲线
- [ ] 分析了温度对频率的影响机制

---

### 第 54 天：多体系统中的热效应

**学习目标**: 将热效应引入多体系统，分析热膨胀对机构行为的影响。

**具体活动**:

1. **模型设计** (30min)
   - 在曲柄滑块机构中引入热效应：
     - 连杆受到热载荷（环境温度升高或局部热源）
     - 连杆热膨胀导致杆长变化
     - 影响滑块位置和运动精度
   - 需要：Multibody Dynamics + Heat Transfer + Thermal Expansion

2. **模型构建** (40min)
   - 从第 4 周的曲柄滑块模型开始
   - 添加 `Heat Transfer in Solids` 物理场
   - 添加 `Thermal Expansion` 多物理场耦合
   - 热边界条件：
     - 连杆施加均匀温度升高 $\Delta T = 50$ K
   - 注意：Multibody Dynamics 中 Rigid Body 不支持热膨胀（刚体不变形）
     - 需要将连杆设为 Flexible Body 或使用 Solid Mechanics

3. **求解与分析** (40min)
   - 对比有/无热效应的滑块位置差异
   - 分析：温升 50K 导致多少位置误差？
   - 时间相关：如果温度是时变的，动态误差如何？

4. **位置精度分析** (30min)
   - 绘制热效应导致的位置偏差-时间曲线
   - 结论：热效应对运动精度的影响有多大？
   - 在控制系统中是否需要补偿热效应？

**预期产出**:
- `models/week08/slider_crank_thermal.mph`
- 热效应导致的运动偏差分析报告

**自检清单**:
- [ ] 在多体系统中引入热-结构耦合
- [ ] 分析了热效应对运动精度的影响
- [ ] 理解了热补偿在精密运动控制中的意义

---

### 第 55 天：MATLAB LiveLink 批量热分析

**学习目标**: 使用 MATLAB LiveLink 对热-结构问题进行批处理和参数化。

**具体活动**:

1. **批量热源扫描** (40min)

   ```matlab
   model = mphload('thermal_beam_transient.mph');
   
   % 扫描热通量幅值
   q_values = [1e3, 5e3, 1e4, 5e4, 1e5];  % W/m²
   max_disp = zeros(size(q_values));
   max_stress = zeros(size(q_values));
   
   for i = 1:length(q_values)
       model.param.set('q0', num2str(q_values(i)));
       model.study('std1').run;
       
       % 提取稳态结果
       u = mphglobal(model, 'comp1.u');
       stress = mphglobal(model, 'comp1.solid.mises');
       
       max_disp(i) = max(abs(u));
       max_stress(i) = max(stress);
   end
   
   % 双 y 轴图
   figure;
   yyaxis left;
   plot(q_values/1e3, max_disp*1e3, 'b-o', 'LineWidth', 2);
   ylabel('Max Displacement (mm)');
   yyaxis right;
   plot(q_values/1e3, max_stress/1e6, 'r-s', 'LineWidth', 2);
   ylabel('Max Stress (MPa)');
   xlabel('Heat Flux (kW/m^2)');
   legend('Displacement', 'Stress');
   title('Thermal-Mechanical Response vs Heat Flux');
   grid on;
   ```

2. **材料热属性的影响** (30min)
   - 扫描热膨胀系数 $\alpha = [5, 10, 15, 20, 25] \times 10^{-6}$ /K
   - 对应不同材料：低膨胀合金 → 铝 → 钢 → 塑料
   - 分析：热膨胀系数对热应力和变形的影响

3. **多物理场敏感性分析** (40min)
   - 构建完整的热-结构参数敏感性分析：
     - 输入参数：热源强度、热导率、热膨胀系数、弹性模量
     - 输出指标：最大位移、最大应力、固有频率偏移
   - 结论：哪个参数对热-结构响应影响最大？
   - 生成敏感性热图

**预期产出**:
- `scripts/thermal_livelink_batch.m` — 批处理脚本
- 热-结构敏感性分析报告

**自检清单**:
- [ ] 完成了热源强度参数扫描
- [ ] 完成了热膨胀系数参数扫描
- [ ] 完成了多参数敏感性分析
- [ ] 总结了关键敏感性因素

---

### 第 56 天：周末总结

**学习目标**: 回顾本周内容，整理模型和笔记。

**具体活动**:

1. **本周回顾** (30min)
   - 第 50-55 天内容回顾
   - 重点：热-结构耦合、温度对模态的影响、多体热效应

2. **模型与笔记整理** (40min)
   - 模型归档到 `models/week08/`
   - 整理热-结构耦合知识结构

3. **预习下周** (20min)
   - 阅读 Week09.md
   - 了解流-固耦合基本概念

**本周交付物清单**:

- [ ] `models/week08/thermal_beam.mph`
- [ ] `models/week08/thermal_beam_transient.mph`
- [ ] `models/week08/thermal_modal_analysis.mph`
- [ ] `models/week08/slider_crank_thermal.mph`
- [ ] `scripts/thermal_livelink_batch.m`
- [ ] `docs/week08_notes.md`
- [ ] README.md 日志更新

**里程碑检查**:

| 检查项 | 完成情况 |
|--------|----------|
| 理解热-结构耦合理论 | 🟡 / 🟢 |
| 完成稳态热-结构耦合 | 🟡 / 🟢 |
| 完成瞬态热-结构耦合 | 🟡 / 🟢 |
| 分析了温度对频率的影响 | 🟡 / 🟢 |
| 多体系统中引入热效应 | 🟡 / 🟢 |
| MATLAB 批量热分析 | 🟡 / 🟢 |
