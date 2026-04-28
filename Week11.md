# 第 11 周：模型降阶与状态空间导出

> **阶段**: E — 参数化、灵敏度分析与验证性研究
> **时间**: 第 71-77 天
> **目标**: 掌握 COMSOL 的模型降阶 (Model Order Reduction) 和状态空间模型导出功能，为控制系统设计提供接口。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 71 天 | 模型降阶理论 | MOR 基础、Krylov 子空间、POD | 1.5h |
| 第 72 天 | COMSOL State Space 导出 | 状态空间节点设置 | 2h |
| 第 73 天 | 降阶模型验证 | 全阶 vs 降阶模型对比 | 2h |
| 第 74 天 | 控制器设计与联合仿真 | MATLAB/Simulink 联合仿真 | 2h |
| 第 75 天 | 参数化降阶模型 | 不同参数下的降阶模型 | 2h |
| 第 76 天 | 综合应用：柔性结构控制 | 从模型降阶到控制仿真全流程 | 2h |
| 第 77 天 | 周末总结 + 阶段 E 回顾 | 阶段 E 总结 | 3h |

---

## 每日详细计划

### 第 71 天：模型降阶理论

**学习目标**: 理解模型降阶 (MOR) 的基本理论和方法。

**具体活动**:

1. **模型降阶概念** (30min)
   - 为什么需要模型降阶？
     - FEM 模型自由度过多（$10^5-10^7$），不适合实时控制
     - 控制器设计需要低阶模型（$10-100$ 阶）
   - 基本思想：将高维系统投影到低维子空间
   - $\dot{x} = Ax + Bu$ → $\dot{x}_r = A_r x_r + B_r u$

2. **MOR 方法** (30min)
   - Krylov 子空间方法 (Moment Matching)：
     - 匹配传递函数的前若干阶矩
     - PRIMA, SPRIM 算法
   - 本征正交分解 (POD / Proper Orthogonal Decomposition)：
     - 对快照数据做 SVD
     - 保留能量最大的模态
   - 平衡截断 (Balanced Truncation)：
     - 基于可控性/可观性格拉姆矩阵
     - 截断不可控/不可观的子空间

3. **COMSOL 中的 MOR** (30min)
   - COMSOL 支持两种降阶策略：
     - `State Space` 节点：提取状态空间模型
     - `Reduced Order Model` 节点：ROM 构建
   - 降阶选项：
     - 指定输出/输入端口
     - 指定保留模态数
     - 频率范围

**预期产出**:
- MOR 理论学习笔记
- 理解不同降阶方法的优缺点

**自检清单**:
- [ ] 理解模型降阶的必要性
- [ ] 了解 Krylov、POD 和平衡截断
- [ ] 了解 COMSOL 中的 MOR 节点

---

### 第 72 天：COMSOL State Space 导出

**学习目标**: 使用 COMSOL 的 State Space 节点导出状态空间模型。

**具体活动**:

1. **模型准备** (30min)
   - 打开简支梁模型（第 2 周）
   - 或创建一个新的悬臂梁模型：
     - 维度：`3D` 或 `2D`
     - 物理场：`Solid Mechanics`
     - 研究：`Eigenfrequency`（用于后续对比）
   - 几何：悬臂梁 $1.0 \times 0.02 \times 0.01$ m
   - 材料：`Structural Steel`

2. **State Space 节点设置** (40min)
   - `Study → State Space` 添加状态空间研究
   - 设置输入 (Inputs)：
     - 在梁自由端添加 `Point Load` 作为输入
     - 输入变量：$F_z$（z 方向集中力）
   - 设置输出 (Outputs)：
     - 输出变量：$w_{tip}$（自由端 z 方向位移）
     - 可以添加多个输出（速度、加速度、应变等）
   - 降阶设置：
     - 方法：`Krylov` 或 `Modal truncation`
     - 保留阶数：$n = 10$
     - 感兴趣频率范围：$[0, 1000]$ Hz

3. **运行与导出** (30min)
   - 运行 State Space 研究
   - 查看降阶前后的 Bode 图对比
   - 导出状态空间矩阵到 `.mat` 文件：
     - `Export → State Space Matrix`
     - 格式：MATLAB .mat
     - 包含：$A_r, B_r, C_r, D_r$

**预期产出**:
- `models/week11/state_space_beam.mph`
- `models/week11/ss_beam.mat` — 状态空间矩阵

**自检清单**:
- [ ] 正确设置了输入和输出
- [ ] State Space 研究运行成功
- [ ] 导出了状态空间矩阵
- [ ] 查看了 Bode 图对比

---

### 第 73 天：降阶模型验证

**学习目标**: 系统验证降阶模型的精度和适用范围。

**具体活动**:

1. **频域验证** (30min)
   - 在 MATLAB 中加载状态空间模型：
     ```matlab
     load('ss_beam.mat');
     % 变量名可能为 A_r, B_r, C_r, D_r
     
     % 构建状态空间系统
     sys = ss(A_r, B_r, C_r, D_r);
     
     % Bode 图
     figure;
     bode(sys);
     grid on;
     title('Reduced Order Model Bode Plot');
     
     % 频率响应与全阶模型对比
     f = logspace(0, 3, 100);
     w = 2*pi*f;
     mag_rom = squeeze(freqresp(sys, w));
     ```

2. **时域验证** (40min)
   - 施加相同的输入信号：
     ```matlab
     % 阶跃响应
     figure;
     step(sys);
     title('Step Response of ROM');
     grid on;
     
     % 脉冲响应
     figure;
     impulse(sys);
     title('Impulse Response of ROM');
     grid on;
     
     % 与 COMSOL 全阶瞬态分析对比
     t = 0:0.001:1;
     u = sin(2*pi*50*t);  % 50 Hz 正弦激励
     y_rom = lsim(sys, u, t);
     
     % 从 COMSOL 提取全阶结果并对比
     ```

3. **精度评估** (30min)
   - 误差指标：
     - H∞ 误差：$\|G - G_r\|_\infty$
     - 时域 RMSE：$\sqrt{\frac{1}{N}\sum(y_i - \hat{y}_i)^2}$
   - 对比不同降阶阶数（5, 10, 20, 50）的精度
   - 结论：多少阶足够精确？

**预期产出**:
- `scripts/rom_validation.m` — ROM 验证脚本
- 降阶模型精度分析报告

**自检清单**:
- [ ] 在 MATLAB 中加载了 ROM
- [ ] 完成了频域验证 (Bode 图)
- [ ] 完成了时域验证
- [ ] 量化了降阶误差

---

### 第 74 天：控制器设计与联合仿真

**学习目标**: 基于降阶模型设计控制器，并在 COMSOL 全阶模型上验证。

**具体活动**:

1. **控制器设计** (40min)
   - 基于 ROM 设计控制器：
     ```matlab
     load('ss_beam.mat');
     sys = ss(A_r, B_r, C_r, D_r);
     
     % PID 控制器设计
     [Gm, Pm, Wcg, Wcp] = margin(sys);
     [C_pid, info] = pidtune(sys, 'pidf');
     
     % LQR 控制器设计
     Q = C_r' * C_r;
     R = 1e-6;
     K_lqr = lqr(sys, Q, R);
     
     % H∞ 控制器设计
     % (可选)
     ```

2. **MATLAB/Simulink 联合仿真** (40min)
   - 在 Simulink 中搭建控制系统：
     - 使用 COMSOL 全阶模型作为被控对象
     - 使用设计的控制器
     - 添加传感器噪声和执行器饱和
   - COMSOL 与 Simulink 的接口：
     - 方法 1：LiveLink for Simulink
     - 方法 2：S-Function 封装 COMSOL 模型
     - 方法 3：导出 ROM 直接在 Simulink 中使用

3. **控制器性能验证** (30min)
   - 对比开环 vs 闭环响应
   - 阶跃跟踪性能
   - 扰动抑制能力
   - 鲁棒性分析（参数摄动）

**预期产出**:
- `scripts/controller_design.m` — 控制器设计脚本
- 联合仿真结果（开环 vs 闭环对比）

**自检清单**:
- [ ] 基于 ROM 设计了 PID/LQR 控制器
- [ ] 完成了 Simulink 联合仿真
- [ ] 验证了控制器性能
- [ ] 分析了鲁棒性

---

### 第 75 天：参数化降阶模型

**学习目标**: 研究系统参数变化对降阶模型的影响。

**具体活动**:

1. **参数化 ROM 研究** (40min)
   - 降阶模型对参数的依赖性：
     - 在不同几何参数下分别导出 ROM
     - 对比不同参数下 ROM 的极点位置
     - 绘制参数-极点轨迹图

2. **参数变化对 ROM 精度的影响** (40min)
   - 在名义参数附近扰动：
     - 梁长 ±10%
     - 弹性模量 ±10%
     - 密度 ±10%
   - 对每个参数扰动重新导出 ROM
   - 评估：
     - 名义 ROM 对参数摄动的鲁棒性
     - 何时需要重新导出 ROM？

3. **多工况 ROM** (30min)
   - 构建覆盖参数空间的 ROM 库
   - 或使用插值/机器学习方法构建参数化 ROM (pROM)

**预期产出**:
- `models/week11/parametric_rom_study.mph`
- 参数-极点轨迹图
- ROM 参数敏感性分析

**自检清单**:
- [ ] 研究了参数对 ROM 的影响
- [ ] 分析了 ROM 的鲁棒性
- [ ] 理解了多工况 ROM 的构建方法

---

### 第 76 天：综合应用 — 柔性结构振动控制

**学习目标**: 完成从 FEM 建模→模型降阶→控制器设计→闭环验证的完整流程。

**具体活动**:

1. **系统设定** (30min)
   - 柔性梁模型（第 2 周的简支梁或悬臂梁）
   - 控制目标：抑制梁自由端在外部扰动下的振动
   - 执行器：在梁上施加控制力（压电作动器或集中力）
   - 传感器：测量梁上某点的位移/速度/加速度

2. **全流程实现** (60min)
   - 步骤 1：建立 COMSOL 全阶 FEM 模型
   - 步骤 2：导出 State Space ROM（保留 10 阶）
   - 步骤 3：在 MATLAB 中加载 ROM，设计 LQR 控制器
   - 步骤 4：在 Simulink 中搭建闭环系统
     - 被控对象：全阶 COMSOL 模型（通过 LiveLink）
     - 控制器：LQR 状态反馈（或基于观测器的输出反馈）
   - 步骤 5：运行闭环仿真
   - 步骤 6：提取并分析结果

3. **结果分析与报告** (30min)
   - 开环 vs 闭环对比：
     - 振动衰减时间
     - 最大振幅
     - 控制能量消耗
   - 参数化分析：
     - 不同权重矩阵 Q, R 对控制效果的影响
   - 生成完整的分析报告

**预期产出**:
- `models/week11/flexible_beam_control.mph`
- `scripts/full_flow_control.m` — 完整控制流程脚本
- 开环 vs 闭环对比结果

**自检清单**:
- [ ] 完成了从建模到控制的全流程
- [ ] 验证了控制器的有效性
- [ ] 分析了不同 Q, R 的影响
- [ ] 生成了完整的分析报告

---

### 第 77 天：阶段 E 总结

**学习目标**: 全面回顾阶段 E（第 10-11 周）内容。

**具体活动**:

1. **阶段 E 知识回顾** (40min)
   - [ ] 参数化建模规范
   - [ ] Parametric Sweep 高级用法
   - [ ] 灵敏度分析（局部/全局）
   - [ ] COMSOL Sensitivity 接口
   - [ ] MATLAB/Python 批处理
   - [ ] 模型降阶理论
   - [ ] COMSOL State Space 导出
   - [ ] 降阶模型验证
   - [ ] 控制系统联合仿真
   - [ ] 参数化 ROM

2. **最终综合练习** (60min)
   - 题目：对一个两连杆机构
     - 建立完全参数化的多体动力学模型
     - 进行全局灵敏度分析（识别关键参数）
     - 基于线性化模型导出状态空间模型
     - 设计并验证控制器（抑制振动/跟踪轨迹）

3. **阶段总结文档** (30min)
   - 撰写阶段 E 总结

4. **预习第 12 周** (20min)
   - 阅读 Week12.md
   - 准备研究方向实战仿真材料

**阶段 E 交付物清单**:

- [ ] `models/week11/state_space_beam.mph`
- [ ] `models/week11/parametric_rom_study.mph`
- [ ] `models/week11/flexible_beam_control.mph`
- [ ] `scripts/rom_validation.m`
- [ ] `scripts/controller_design.m`
- [ ] `scripts/full_flow_control.m`
- [ ] `docs/phaseE_summary.md`
- [ ] 综合练习成果
- [ ] README.md 日志更新
