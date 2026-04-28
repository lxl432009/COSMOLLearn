# 第 10 周：参数扫描与灵敏度分析

> **阶段**: E — 参数化、灵敏度分析与验证性研究
> **时间**: 第 64-70 天
> **目标**: 掌握 COMSOL 和 MATLAB LiveLink 中高级参数化方法，系统学习灵敏度分析的原理和实现。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 64 天 | 参数化建模方法论 | 参数组织、命名规范、可复现性设计 | 1.5h |
| 第 65 天 | COMSOL Parametric Sweep 高级用法 | 嵌套扫描、批处理、数据导出策略 | 2h |
| 第 66 天 | 灵敏度分析理论 | 局部灵敏度、全局灵敏度、OFAT、EFAST | 2h |
| 第 67 天 | COMSOL 内置灵敏度分析 | Sensitivity 接口的使用 | 2h |
| 第 68 天 | MATLAB LiveLink 灵敏度脚本 | 使用 MATLAB 进行全局灵敏度分析 | 2h |
| 第 69 天 | Python API 高级批处理 | 使用 Python 进行大规模参数扫描 | 2h |
| 第 70 天 | 周末总结 | 回顾、笔记整理、项目归档 | 2h |

---

## 每日详细计划

### 第 64 天：参数化建模方法论

**学习目标**: 建立科学的参数化建模规范，提高模型可复现性和可维护性。

**具体活动**:

1. **参数命名与组织规范** (30min)
   - 建议的命名约定：
     - 几何参数：`L1`, `L2`, `w`, `h`, `r`
     - 材料参数：`E`, `rho`, `nu`, `alpha`
     - 载荷参数：`F0`, `P0`, `q0`, `omega`
     - 控制参数：`tol`, `dt`, `N_eigen`
   - 添加注释说明每个参数的物理意义和单位

2. **参数层级管理** (30min)
   - 全局参数 (Global Parameters)
   - 组件参数 (Component Parameters)
   - 函数和变量中的参数引用
   - 参数依赖关系（如 $r_1 = m z_1 / 2$）

3. **可复现性设计** (30min)
   - 模型文件结构规范：
     ```
     模型文件.mph
     ├── 全局参数（完整的参数表）
     ├── 几何（完全参数化）
     ├── 物理场（参数化引用）
     ├── 网格（参考几何参数）
     ├── 研究（参数化设置）
     └── 结果（预制结果组）
     ```
   - 文档化：每个模型附带参数说明和建模步骤

4. **回顾与优化现有模型** (20min)
   - 检查第 1-9 周的模型是否符合参数化规范
   - 重新组织两连杆模型的参数

**预期产出**:
- 参数化建模规范文档
- 优化后的参数化模型模板

**自检清单**:
- [ ] 制定了参数命名规范
- [ ] 理解了参数层级管理
- [ ] 掌握了可复现性设计方法
- [ ] 优化了现有模型的参数化

---

### 第 65 天：Parametric Sweep 高级用法

**学习目标**: 掌握 COMSOL 内置 Parametric Sweep 的高级功能。

**具体活动**:

1. **嵌套扫描** (30min)
   - 使用嵌套参数扫描：
     - 外循环：初始角度 $\theta_0 = [30^\circ, 60^\circ, 90^\circ]$
     - 内循环：阻尼系数 $c = [0, 0.01, 0.05, 0.1]$
   - `Study → Parametric Sweep`
     - 添加参数 1：`theta0`
     - 添加参数 2：`c`
     - 指定扫描类型：`All combinations`

2. **扫描结果的数据导出** (30min)
   - 使用 `Results → Table` 收集扫描结果
   - 导出为 CSV/Excel 格式
   - 在 MATLAB 中导入和可视化

3. **批处理优化** (30min)
   - 自定义扫描输出：
     - 定义 `Global Evaluation` 节点提取关键指标
     - 自动计算统计值（最大值、最小值、均值）
   - 批量绘图：
     - 使用 `Results → Parametric` 结果组
     - 自动生成不同参数组合的曲线图

4. **大规模扫描的内存管理** (20min)
   - 生成 vs 存储结果的策略
   - 使用 `Store results` 选项控制输出
   - 分批运行的技巧

**预期产出**:
- `models/week10/advanced_parametric_sweep.mph`
- 嵌套扫描结果和导出数据

**自检清单**:
- [ ] 掌握了嵌套参数扫描
- [ ] 能导出扫描结果
- [ ] 能批量生成结果图
- [ ] 了解大规模扫描的内存管理

---

### 第 66 天：灵敏度分析理论

**学习目标**: 全面理解灵敏度分析的理论和方法。

**具体活动**:

1. **局部灵敏度分析** (30min)
   - 定义：$S_i = \partial Y / \partial X_i$ 在名义点处
   - 数值计算：有限差分 $S_i \approx (Y(X_i+\Delta) - Y(X_i))/\Delta$
   - 归一化灵敏度：$S_i^{norm} = (X_i/Y) \cdot (\partial Y / \partial X_i)$
   - 适用场景：参数变化范围较小的线性系统

2. **全局灵敏度分析** (45min)
   - 方法 1：OFAT (One-Factor-At-a-Time)
     - 每次改变一个参数，保持其他固定
     - 简单但无法捕捉交互效应
   - 方法 2：Screening (Morris 方法)
     - 在参数空间进行定向搜索
     - 识别重要参数
   - 方法 3：基于方差分解 (Sobol' / EFAST)
     - 一阶效应指数 $S_i$
     - 总效应指数 $S_{Ti}$
     - 捕捉参数交互效应

3. **与 COMSOL 的结合** (15min)
   - COMSOL 内置的 `Sensitivity` 研究
     - 只支持局部灵敏度（梯度计算）
   - 全局灵敏度需要外部实现（MATLAB/Python）

**预期产出**:
- 灵敏度分析理论学习笔记
- 理解不同方法的适用范围和局限性

**自检清单**:
- [ ] 理解局部灵敏度分析
- [ ] 了解 OFAT 方法
- [ ] 了解 Morris 和 Sobol' 方法
- [ ] 了解 COMSOL Sensitivity 研究的限制

---

### 第 67 天：COMSOL 内置灵敏度分析

**学习目标**: 使用 COMSOL 内置的 Sensitivity 接口进行灵敏度分析。

**具体活动**:

1. **模型准备** (20min)
   - 打开两连杆参数化模型
   - 研究类型：添加 `Sensitivity` 研究节点
     - 需要先有 `Time Dependent` 或 `Stationary` 研究

2. **Sensitivity 设置** (30min)
   - `Study → Sensitivity`
   - 定义目标函数 (Objective Function)：
     - 如：$F_{obj} = \max(\theta_1(t))$（最大摆动角度）
     - 或：$F_{obj} = \int_0^T \theta_1^2(t) dt$（累积角度）
   - 定义控制变量 (Control Variables)：
     - 几何参数：$L_1, L_2$
     - 初始条件：$\theta_{10}, \theta_{20}$
     - 物理参数：$m_1, m_2, c_1, c_2$
   - 设置扰动大小 (Step size)

3. **运行与分析** (30min)
   - 运行 Sensitivity 研究
   - 查看灵敏度结果表
   - 绘制灵敏度直方图
   - 解释结果：
     - 哪个参数对最大摆动角度影响最大？
     - 哪个参数几乎不影响结果？

4. **结果验证** (30min)
   - 手动验证灵敏度值（有限差分）
   - 使用 MATLAB 脚本验证 COMSOL 的计算精度

**预期产出**:
- `models/week10/sensitivity_analysis.mph`
- 灵敏度分析结果表
- 灵敏度直方图和验证报告

**自检清单**:
- [ ] 正确设置了 Sensitivity 研究
- [ ] 定义了合适的控制变量和目标函数
- [ ] 成功运行并获取灵敏度结果
- [ ] 验证了灵敏度计算精度

---

### 第 68 天：MATLAB LiveLink 灵敏度脚本

**学习目标**: 使用 MATLAB LiveLink 实现全局灵敏度分析。

**具体活动**:

1. **MATLAB 实现 OFAT** (30min)
   ```matlab
   model = mphload('double_pendulum_final.mph');
   
   % OFAT 灵敏度分析
   params = {'L1', 'L2', 'm1', 'm2'};
   nominal = [0.5, 0.4, 0.2, 0.2];
   ranges = [0.3, 0.7; 0.2, 0.6; 0.1, 0.5; 0.1, 0.5];
   n_points = 10;
   
   results = struct();
   for i = 1:length(params)
       values = linspace(ranges(i,1), ranges(i,2), n_points);
       outputs = zeros(size(values));
       for j = 1:n_points
           % 保持其他参数不变
           for k = 1:length(params)
               if k == i
                   model.param.set(params{k}, num2str(values(j)));
               else
                   model.param.set(params{k}, num2str(nominal(k)));
               end
           end
           model.study('std1').run;
           theta = mphglobal(model, 'comp1.mbd.theta_rm1');
           outputs(j) = max(abs(theta));
       end
       results.(params{i}) = struct('values', values, 'outputs', outputs);
   end
   ```

2. **结果可视化** (40min)
   - 绘制各参数的灵敏度曲线（叠加图）
   - 计算归一化灵敏度
   - 绘制灵敏度帕累托图（最重要参数排序）

3. **交互效应分析 (可选)** (40min)
   - 双参数扫描：$(L_1, L_2)$ 或 $(m_1, m_2)$
   - 绘制等高线图
   - 分析参数之间的交互效应

**预期产出**:
- `scripts/global_sensitivity_ofat.m` — OFAT 灵敏度脚本
- 灵敏度曲线图和帕累托图

**自检清单**:
- [ ] 实现了 MATLAB OFAT 灵敏度分析
- [ ] 生成了灵敏度可视化结果
- [ ] 识别了最敏感的参数
- [ ] 分析了参数交互效应

---

### 第 69 天：Python API 高级批处理

**学习目标**: 使用 Python 进行大规模参数扫描和灵敏度分析。

**具体活动**:

1. **Python FSI 参数扫描** (40min)

   ```python
   import subprocess
   import numpy as np
   import pandas as pd
   from itertools import product
   
   # 参数空间定义
   param_space = {
       'L1': np.linspace(0.3, 0.7, 10),
       'L2': np.linspace(0.2, 0.6, 10),
       'theta1_0': [np.pi/4, np.pi/3, np.pi/2],
   }
   
   # 生成所有参数组合的子集（避免组合爆炸）
   param_combinations = list(product(*[
       param_space['L1'],
       param_space['L2'],
       param_space['theta1_0']
   ]))
   
   # 只选取部分组合进行扫描
   sample = param_combinations[::len(param_combinations)//50]
   
   results = []
   for L1, L2, theta1_0 in sample:
       params = {
           'L1': L1,
           'L2': L2,
           'theta1_0': theta1_0
       }
       param_str = ' '.join([f'-param {k}={v}' for k, v in params.items()])
       cmd = f'comsolbatch -input double_pendulum_final.mph {param_str} -output tmp.mph'
       subprocess.run(cmd, shell=True, capture_output=True)
       results.append({**params, 'status': 'completed'})
   
   df = pd.DataFrame(results)
   df.to_csv('batch_results.csv', index=False)
   print(f'Completed {len(results)} simulations')
   ```

2. **结果汇总与分析** (30min)
   - 使用 pandas 读取 CSV 结果
   - 分组统计和可视化
   - 生成汇总报告

3. **并行批处理** (30min)
   - 使用 Python `multiprocessing` 并行运行多个 COMSOL 实例
   - 注意事项：
     - 每个实例需要独立的输出文件
     - 监控系统资源使用
     - 错误处理和重试机制

**预期产出**:
- `scripts/python_batch_scan.py`
- 批处理结果和可视化

**自检清单**:
- [ ] 实现了 Python 批处理脚本
- [ ] 能处理大规模参数扫描
- [ ] 掌握了结果汇总方法
- [ ] 了解并行批处理的注意事项

---

### 第 70 天：周末总结

**学习目标**: 回顾本周内容，整理参数化分析工具库。

**具体活动**:

1. **本周回顾** (30min)
   - 第 64-69 天内容回顾
   - 重点：参数化规范、Sensitivity 接口、全局灵敏度、批处理

2. **参数化分析工具库建设** (40min)
   - 整理以下模板脚本：
     - `scripts/templates/parametric_sweep_template.m`
     - `scripts/templates/sensitivity_template.m`
     - `scripts/templates/batch_sweep.py`
   - 整理参数化建模规范文档

3. **预习下周** (20min)
   - 阅读 Week11.md
   - 了解模型降阶和状态空间导出的概念

**本周交付物清单**:

- [ ] `models/week10/advanced_parametric_sweep.mph`
- [ ] `models/week10/sensitivity_analysis.mph`
- [ ] `scripts/templates/parametric_sweep_template.m`
- [ ] `scripts/templates/sensitivity_template.m`
- [ ] `scripts/templates/batch_sweep.py`
- [ ] `scripts/global_sensitivity_ofat.m`
- [ ] `scripts/python_batch_scan.py`
- [ ] `docs/parametric_modeling_standards.md`
- [ ] `docs/week10_notes.md`
- [ ] README.md 日志更新

**里程碑检查**:

| 检查项 | 完成情况 |
|--------|----------|
| 建立了参数化建模规范 | 🟡 / 🟢 |
| 掌握 Parametric Sweep 高级用法 | 🟡 / 🟢 |
| 理解灵敏度分析理论 | 🟡 / 🟢 |
| 使用 COMSOL Sensitivity 接口 | 🟡 / 🟢 |
| MATLAB 全局灵敏度分析 | 🟡 / 🟢 |
| Python 大规模批处理 | 🟡 / 🟢 |
