# 第 5 周：多体系统参数化与交叉验证

> **阶段**: B — 1D/2D 动力学与小型多体系统
> **时间**: 第 29-35 天
> **目标**: 对前三周学到的多体系统进行交叉验证，构建可复用的参数化模型框架，为后续复杂系统打基础。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 29 天 | 两连杆完整参数化模型 | 重写两连杆模型，全面参数化 | 2h |
| 第 30 天 | 曲柄滑块完整参数化模型 | 重写曲柄滑块模型，全面参数化 | 2h |
| 第 31 天 | 驱动与载荷设置深入 | 多种驱动方式（力矩、位置、速度控制） | 2h |
| 第 32 天 | MATLAB LiveLink 后处理制图 | 专业结果的图表生成 | 2h |
| 第 33 天 | 交叉验证：两连杆 vs 文献 | 查找文献数据/论文，与 COMSOL 结果对比 | 2h |
| 第 34 天 | Python API 入门 | COMSOL Python 接口基本操作 | 1.5h |
| 第 35 天 | 周末总结与阶段回顾 | 阶段 B 总结、综合练习 | 3h |

---

## 每日详细计划

### 第 29 天：两连杆全面参数化模型

**学习目标**: 从零开始构建完全参数化的两连杆模型，建立可复用的模板。

**具体活动**:

1. **从零构建参数化模型** (45min)
   - 使用以下参数架构：
     ```
     % 几何参数
     L1 = 0.5     [m]    连杆 1 长度
     L2 = 0.4     [m]    连杆 2 长度
     w  = 0.02    [m]    截面宽度
     h  = 0.02    [m]    截面高度
     
     % 材料参数
     rho = 7850   [kg/m^3]  密度（钢）
     E   = 200e9  [Pa]     杨氏模量
     
     % 初始条件
     theta1_0 = pi/2  [rad]  关节 1 初始角度
     theta2_0 = 0     [rad]  关节 2 初始角度
     
     % 控制参数
     damping_coeff = 0   [N·m·s/rad]  关节阻尼
     ```
   - 在 `Global Definitions → Parameters` 中系统定义所有参数
   - 所有几何、物理场设置都引用这些参数

2. **添加关节阻尼** (20min)
   - 在 `Revolute Joint` 设置中添加阻尼：
     - `Joint Damping` 节点
     - 阻尼系数 $c = 0.01$ N·m·s/rad
   - 对比无阻尼和有阻尼情况

3. **结果的系统组织** (25min)
   - 创建多个预制结果组：
     - 角度-时间图
     - 能量图
     - 关节反力图
     - 相图
     - 动画

4. **添加报告模板** (20min)
   - 使用 `Results → Report` 生成报告
   - 包含模型参数、结果图、关键数据

**预期产出**:
- `models/week05/double_pendulum_final.mph` — 完全参数化模板
- 参数化定义文档

**自检清单**:
- [ ] 所有几何参数引用全局参数
- [ ] 物理场设置引用全局参数
- [ ] 初始条件引用全局参数
- [ ] 添加了阻尼模型
- [ ] 组织了预制结果组

---

### 第 30 天：曲柄滑块全面参数化模型

**学习目标**: 重写曲柄滑块模型为完全参数化模板。

**具体活动**:

1. **从零构建参数化模型** (45min)
   - 参数架构：
     ```
     % 几何参数
     r = 0.15    [m]    曲柄长度
     L = 0.5     [m]    连杆长度
     
     % 驱动参数
     rpm_target = 60       [rpm]   目标转速
     omega = rpm_target*2*pi/60  [rad/s]  角速度
     torque = 10            [N·m]   驱动扭矩
     
     % 负载参数
     F_load = 0   [N]    滑块负载力
     ```
   - 从零开始构建，不依赖 Week04 的模型

2. **多种驱动方式实现** (20min)
   - 实现 3 种驱动方法（分别保存为不同版本）：
     - 方法 1：指定运动 (Prescribed Motion) — 位置控制
     - 方法 2：施加扭矩 (Applied Moment) — 力控制
     - 方法 3：初始角速度 + 自由运动

3. **添加摩擦模型** (25min)
   - 在 `Prismatic Joint` 中添加摩擦：
     - `Joint Friction` 节点
     - 库仑摩擦模型：$F_f = \mu F_N$
     - 摩擦系数 $\mu = 0.1$
   - 对比有摩擦和无摩擦的差异

**预期产出**:
- `models/week05/slider_crank_final.mph` — 完全参数化模板
- 3 种驱动方式的对比分析

**自检清单**:
- [ ] 从零构建了参数化曲柄滑块
- [ ] 实现了多种驱动方式
- [ ] 添加了摩擦模型
- [ ] 对比了有无摩擦的差异

---

### 第 31 天：驱动与载荷设置深入

**学习目标**: 深入理解 COMSOL 中的驱动和载荷设置方式，掌握复杂工况的模拟。

**具体活动**:

1. **驱动类型系统学习** (30min)
   - `Prescribed Motion` vs `Applied Force/Torque`：
     - 指定运动：运动学驱动（给定位置/速度）
     - 力/力矩驱动：动力学驱动（给定力/力矩）
   - 适用场景：
     - 电机驱动：指定角速度或力矩
     - 弹簧驱动：弹簧力
     - 用户自定义：使用函数或表达式

2. **时变函数定义** (30min)
   - 在 `Global Definitions → Functions` 中定义：
     - `Step` 函数：阶跃载荷
     - `Rectangle` 函数：脉冲载荷
     - `Gaussian` 函数：平滑脉冲
     - `Piecewise` 函数：分段载荷
     - `Waveform` 函数：简谐/方波/三角波
   - 示例：电机启动过程的加速度曲线

3. **复杂载荷案例** (30min)
   - 案例：曲柄滑块带外部负载
     - 在滑块上施加随时间变化的力
     - 例如：$F(t) = 100 \cdot H(t-0.5)$（0.5s 后加载 100N）
     - 分析负载对运动的影响
   - 案例：带弹簧负载
     - 在滑块上连接一个弹簧到固定点
     - 分析系统的等效刚度效应

4. **组合驱动与载荷** (20min)
   - 同时施加驱动 + 负载 + 摩擦
   - 分析系统的综合响应
   - 与纯运动学驱动结果对比

**预期产出**:
- `models/week05/advanced_driving.mph` — 复杂驱动/载荷模型
- 多种时变函数的应用示例

**自检清单**:
- [ ] 理解 Prescribed Motion 和 Applied Force 的区别
- [ ] 掌握时变函数定义方法
- [ ] 实现了复杂载荷案例
- [ ] 能进行组合驱动/载荷分析

---

### 第 32 天：MATLAB LiveLink 后处理制图

**学习目标**: 掌握使用 MATLAB LiveLink 生成专业质量的结果图表。

**具体活动**:

1. **数据提取与整理** (30min)

   ```matlab
   model = mphload('double_pendulum_final.mph');
   
   % 提取多组数据
   t = mphglobal(model, 't');
   
   % 多个角度和能量
   theta1 = mphglobal(model, 'comp1.mbd.theta_rm1');
   theta2 = mphglobal(model, 'comp1.mbd.theta_rm2');
   Ek = mphglobal(model, 'comp1.mbd.T_kin');
   Ep = mphglobal(model, 'comp1.mbd.W_s');
   
   % 整理为结构体
   data = struct();
   data.time = t;
   data.theta1 = theta1 * 180/pi;  % 转角度
   data.theta2 = theta2 * 180/pi;
   data.total_energy = Ek + Ep;
   ```

2. **专业图表生成** (40min)

   ```matlab
   % 两连杆角度图 — 学术论文标准
   figure('Position', [100, 100, 800, 400]);
   
   % 子图 1：角度-时间
   subplot(1,2,1);
   h1 = plot(t, data.theta1, 'b-', 'LineWidth', 1.5); hold on;
   h2 = plot(t, data.theta2, 'r--', 'LineWidth', 1.5);
   xlabel('Time (s)', 'FontSize', 12);
   ylabel('Angle (deg)', 'FontSize', 12);
   legend([h1, h2], {'$\theta_1$', '$\theta_2$'}, ...
       'Interpreter', 'latex', 'FontSize', 11);
   title('Joint Angles', 'FontSize', 13);
   grid on;
   set(gca, 'FontName', 'Times New Roman', 'FontSize', 11);
   
   % 子图 2：能量-时间
   subplot(1,2,2);
   plot(t, Ek, 'g-', 'LineWidth', 1.5); hold on;
   plot(t, Ep, 'm-', 'LineWidth', 1.5);
   plot(t, data.total_energy, 'k-', 'LineWidth', 2);
   xlabel('Time (s)', 'FontSize', 12);
   ylabel('Energy (J)', 'FontSize', 12);
   legend('Kinetic', 'Potential', 'Total', ...
       'FontSize', 11);
   title('Energy Evolution', 'FontSize', 13);
   grid on;
   set(gca, 'FontName', 'Times New Roman', 'FontSize', 11);
   
   % 保存为高分辨率图片
   exportgraphics(gcf, 'figures/double_pendulum_results.png', ...
       'Resolution', 300);
   ```

3. **生成动画** (20min)

   ```matlab
   % 从 COMSOL 导出动画帧
   model.result('pg3').run;  % 3D 结果组
   model.result('pg3').export('anim').set('filename', 'animation.gif');
   model.result('pg3').export('anim').run;
   ```

4. **批量导出报告** (20min)
   - 使用 MATLAB 循环处理多个模型
   - 自动生成对比图表
   - 导出为 PDF 报告

**预期产出**:
- `scripts/postprocessing_template.m` — 后处理模板脚本
- `figures/` 目录下的结果图表

**自检清单**:
- [ ] 掌握数据提取和整理
- [ ] 能生成学术级别图表
- [ ] 会导出动画
- [ ] 能批量处理多个模型

---

### 第 33 天：交叉验证 — 两连杆 vs 文献数据

**学习目标**: 查找文献中的实验/仿真数据，与 COMSOL 结果对比验证。

**具体活动**:

1. **文献查找** (30min)
   - 查找两连杆/双摆系统的实验数据或高精度仿真数据：
     - 搜索关键词：`double pendulum validation`, `experimental double pendulum`
     - 推荐资源：
       - 学术论文（Google Scholar / IEEE Xplore）
       - ResearchGate 上的公开数据集
       - YouTube 上的实验视频（提取运动数据）
   - 记录文献中的关键参数（几何、质量、初始条件）

2. **参数匹配** (30min)
   - 将 COMSOL 模型参数调整为与文献一致
   - 运行仿真并提取结果
   - 注意：可能需要推断文献中未给出的参数（如阻尼）

3. **结果对比** (40min)
   - 绘制 COMSOL vs 文献的叠加图
   - 定量比较：
     - 均方根误差 (RMSE)
     - 最大误差
     - 相关系数
   - 分析差异来源：
     - 文献使用的模型不同（如考虑柔性、空气阻尼）
     - 参数不匹配
     - 数值方法差异

4. **验证报告** (20min)
   - 撰写验证报告，包含：
     - 文献来源和关键参数
     - 对比方法和结果
     - 差异分析和讨论
     - 结论：COMSOL 模型的可信度

**预期产出**:
- `docs/validation_report.md` — 验证报告
- 对比图（COMSOL vs 文献）
- 定量误差分析

**自检清单**:
- [ ] 找到了合适的文献/实验数据
- [ ] 参数匹配并成功运行
- [ ] 完成了定量对比分析
- [ ] 撰写了验证报告

---

### 第 34 天：Python API 入门

**学习目标**: 了解 COMSOL Python API 的基本用法，能够完成简单的自动化任务。

**具体活动**:

1. **环境配置** (20min)
   - 方式 1：使用 COMSOL 内置 Python
     - 通过 COMSOL 安装目录启动：`COMSOL61/python/python.exe`
   - 方式 2：配置外部 Python
     - 设置环境变量：
       ```bash
       set PYTHONPATH=C:\Program Files\COMSOL61\java\bridge
       set COMSOL_ROOT=C:\Program Files\COMSOL61
       ```
     - 导入 `mph` 模块

2. **基本操作** (30min)

   ```python
   # 导入
   import subprocess
   import numpy as np
   import matplotlib.pyplot as plt
   
   # 方法 1：通过命令行批处理
   def run_comsol(mph_file, params={}, output='tmp.mph'):
       param_str = ' '.join([f'-param {k}={v}' for k, v in params.items()])
       cmd = f'comsolbatch -input {mph_file} {param_str} -output {output}'
       subprocess.run(cmd, shell=True)
   
   # 方法 2：使用 mph 库（COMSOL 6.x+）
   from mph import start, load
   client = start()
   model = load('double_pendulum_final.mph')
   
   # 参数设置
   model.parameters('L1', 0.5)
   
   # 运行
   model.solve()
   
   # 提取结果
   t = model.evaluate('t')
   theta1 = model.evaluate('comp1.mbd.theta_rm1')
   ```

3. **参数扫描示例** (30min)

   ```python
   import numpy as np
   import subprocess
   import os
   
   def run_parameter_sweep():
       base_file = 'slider_crank_final.mph'
       results_dir = 'sweep_results'
       os.makedirs(results_dir, exist_ok=True)
       
       r_values = np.linspace(0.05, 0.25, 10)
       velocities = []
       
       for r in r_values:
           output = f'{results_dir}/r_{r:.3f}.mph'
           cmd = f'comsolbatch -input {base_file} -param r={r:.3f} -output {output}'
           subprocess.run(cmd, shell=True, capture_output=True)
           print(f'Completed r = {r:.3f}')
       
       return velocities
   ```

4. **结果可视化** (20min)

   ```python
   import matplotlib.pyplot as plt
   import pandas as pd
   
   # 读取 COMSOL 导出的 CSV 文件
   data = pd.read_csv('results.csv')
   
   plt.figure(figsize=(10, 6))
   plt.plot(data['t'], data['theta1'], 'b-', label=r'$\theta_1$')
   plt.plot(data['t'], data['theta2'], 'r--', label=r'$\theta_2$')
   plt.xlabel('Time (s)')
   plt.ylabel('Angle (rad)')
   plt.legend()
   plt.grid(True)
   plt.savefig('python_results.png', dpi=300)
   ```

**预期产出**:
- `scripts/python_api_demo.py` — Python API 示例脚本
- 验证 Python 环境配置成功

**自检清单**:
- [ ] Python API 环境配置成功
- [ ] 能加载模型和设置参数
- [ ] 能运行求解和提取结果
- [ ] 能进行基本的参数扫描

---

### 第 35 天：阶段 B 总结与综合练习

**学习目标**: 全面回顾阶段 B（第 3-5 周）的学习内容，完成综合练习。

**具体活动**:

1. **阶段 B 知识回顾** (40min)
   - 核心技能回顾：
     - [ ] 建立多体系统（刚体+关节）
     - [ ] 铰链关节 (Revolute Joint) 设置
     - [ ] 棱柱关节 (Prismatic Joint) 设置
     - [ ] 初始条件设置
     - [ ] 求解器配置与优化
     - [ ] 能量守恒验证
     - [ ] 关节反力分析
     - [ ] 参数化建模
     - [ ] MATLAB LiveLink 自动化
     - [ ] Python API 基础
   - 各模型的对比总结

2. **综合练习：三连杆机构** (60min)
   - 新建一个三连杆机构（相当于两连杆的扩展）
   - 要求：
     - 完全参数化
     - 包含能量分析
     - 一个关节带阻尼
     - 使用 MATLAB LiveLink 进行参数扫描
     - 生成报告
   - 参考参数：
     ```
     L1 = 0.4 m, L2 = 0.3 m, L3 = 0.2 m
     m1 = m2 = m3 = 0.1 kg
     theta1_0 = 60°, theta2_0 = -30°, theta3_0 = 15°
     ```
   - 分析：三连杆的动力学行为与两连杆有何不同？

3. **阶段总结文档** (40min)
   - 撰写阶段 B 总结报告，包含：
     - 学到的核心技能
     - 各模型的对比
     - 遇到的问题和解决方案
     - 关键代码片段
     - 对后续阶段 C 的展望

4. **预习阶段 C** (20min)
   - 阅读 Week06-07 的每日计划
   - 了解接触力学的基本概念
   - 准备接触模型的相关资料

**阶段 B 交付物清单**:

- [ ] `models/week05/double_pendulum_final.mph`
- [ ] `models/week05/slider_crank_final.mph`
- [ ] `models/week05/advanced_driving.mph`
- [ ] `models/week05/three_link.mph`（综合练习）
- [ ] `scripts/postprocessing_template.m`
- [ ] `scripts/python_api_demo.py`
- [ ] `docs/validation_report.md`
- [ ] `docs/phaseB_summary.md` — 阶段 B 总结
- [ ] `docs/week05_notes.md`
- [ ] README.md 日志更新
