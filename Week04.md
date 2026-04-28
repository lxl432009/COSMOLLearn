# 第 4 周：曲柄滑块机构与 MATLAB LiveLink 入门

> **阶段**: B — 1D/2D 动力学与小型多体系统
> **时间**: 第 22-28 天
> **目标**: 建立曲柄滑块机构模型，掌握 Prismatic Joint 的使用，学习 MATLAB LiveLink 进行自动化参数化分析。

---

## 本周总览

| 日期 | 学习内容 | 核心活动 | 预计时长 |
|------|----------|----------|----------|
| 第 22 天 | 曲柄滑块建模 (1) | 几何+刚体+关节（Revolute + Prismatic） | 2h |
| 第 23 天 | 曲柄滑块建模 (2) | 驱动设置、求解、运动学验证 | 2h |
| 第 24 天 | 结果提取与分析 | 滑块位移/速度/加速度、关节反力 | 2h |
| 第 25 天 | MATLAB LiveLink 核心函数 | mphload、param、study、mphglobal、mphplot | 2h |
| 第 26 天 | 使用 LiveLink 进行参数化研究 | 写 MATLAB 脚本自动扫描参数 | 2h |
| 第 27 天 | 理论：运动学与动力学分析 | 机构的运动学正逆解 | 1.5h |
| 第 28 天 | 周末总结 | 回顾、笔记整理、规划下周 | 2h |

---

## 每日详细计划

### 第 22 天：曲柄滑块建模 (1)

**学习目标**: 建立曲柄滑块机构的几何模型，定义刚体和连接关节。

**具体活动**:

1. **理论基础** (15min)
   - 曲柄滑块机构运动学：
     - 曲柄长度 $r$、连杆长度 $L$
     - 滑块位置：$x = r\cos\theta + \sqrt{L^2 - r^2\sin^2\theta}$
     - 滑块速度：$\dot{x} = -r\dot{\theta}\sin\theta - \frac{r^2\dot{\theta}\sin\theta\cos\theta}{\sqrt{L^2 - r^2\sin^2\theta}}$
   - 关节需求：
     - 曲柄-大地：铰链 (Revolute Joint)
     - 曲柄-连杆：铰链 (Revolute Joint)
     - 连杆-滑块：铰链 (Revolute Joint)
     - 滑块-大地：棱柱关节 (Prismatic Joint)

2. **模型参数定义** (10min)
   ```
   r   = 0.15  [m]    曲柄长度
   L   = 0.5   [m]    连杆长度
   w   = 0.02  [m]    截面宽度
   d   = 0.02  [m]    截面厚度
   rpm = 60    [rpm]  曲柄转速
   omega = rpm*2*pi/60  [rad/s]  角速度
   ```

3. **几何与刚体** (30min)
   - 创建三个长方体表示三个部件：
     - 曲柄：Block 1，尺寸 $r \times w \times d$
     - 连杆：Block 2，尺寸 $L \times w \times d$
     - 滑块：Block 3，尺寸 $0.04 \times 0.04 \times 0.04$（小方块）
   - 为每个部件定义 Rigid Body 节点（共 3 个）

4. **关节设置** (45min)
   - 关节 1（曲柄-大地）：Revolute Joint
     - 位置：$(0, 0, 0)$，轴向：z 轴
   - 关节 2（曲柄-连杆）：Revolute Joint
     - 位置：$(r, 0, 0)$，轴向：z 轴
     - 源：Rigid Body 1 (曲柄)
     - 目标：Rigid Body 2 (连杆)
   - 关节 3（连杆-滑块）：Revolute Joint
     - 位置：$(r+L, 0, 0)$，轴向：z 轴
     - 源：Rigid Body 2 (连杆)
     - 目标：Rigid Body 3 (滑块)
   - 关节 4（滑块-大地）：Prismatic Joint
     - 位置：$(r+L, 0, 0)$
     - 平移轴：x 轴（滑块沿水平方向滑动）

**预期产出**:
- `slider_crank_base.mph` 模型
- 三个刚体 + 四个关节（3 Revolute + 1 Prismatic）

**自检清单**:
- [ ] 正确创建了三个刚体部件
- [ ] 三个铰链关节位置正确
- [ ] 棱柱关节轴方向正确
- [ ] 模型自由度为 1（曲柄旋转驱动）

---

### 第 23 天：曲柄滑块建模 (2) — 驱动与求解

**学习目标**: 设置驱动和求解参数，运行机构运动仿真。

**具体活动**:

1. **驱动设置** (30min)
   - 在 `Revolute Joint 1`（曲柄-大地）中设置驱动：
     - 启用 `Prescribed motion`（指定运动）
     - 选择 `Prescribed rotational displacement`
     - 指定角度：$\theta(t) = \omega \cdot t$
   - 或使用 `Rigid Body` 的初始角速度：
     - 简单方法：给曲柄一个初始角速度 $\omega$
     - 验证无驱动时曲柄在重力作用下的摆动

2. **重力设置** (10min)
   - 确认重力方向（-z 或 -y）
   - 注意：曲柄滑块通常在水平面工作，或考虑重力影响

3. **求解器设置** (20min)
   - 时间范围：$[0, 2]$ s（覆盖约 2 转）
   - 步长：$0.001$ s
   - 求解器：`BDF`
   - 容差：Relative $10^{-3}$, Absolute $10^{-4}$

4. **运行求解** (10min)
   - 运行并监控求解进度

5. **快速运动验证** (20min)
   - 创建滑块位移-时间图
   - 目视检查是否存在异常
   - 运动是否平滑、周期是否合理

**预期产出**:
- 完成求解的 `slider_crank_base.mph`
- 滑块位移-时间曲线（初步）

**自检清单**:
- [ ] 设置了正确的驱动方式
- [ ] 求解器配置合理
- [ ] 模型求解成功
- [ ] 滑块运动行为物理合理

---

### 第 24 天：结果提取与分析

**学习目标**: 提取并分析曲柄滑块的运动学参数，与理论值对比验证。

**具体活动**:

1. **运动学参数提取** (30min)
   - 提取滑块位移 $x(t)$
   - 对位移数值微分得到速度和加速度：
     - 方法 1：直接在 COMSOL 中使用 `d(u,t)` 求导
     - 方法 2：导出数据到 MATLAB 后数值微分
   - 绘制位移、速度、加速度的三合一图

2. **与理论解对比** (40min)
   - 在 MATLAB 中计算理论运动学：
     ```matlab
     r = 0.15; L = 0.5; omega = 2*pi; % 60 rpm
     theta = omega * t;
     x_theory = r*cos(theta) + sqrt(L^2 - (r*sin(theta)).^2);
     ```
   - 与 COMSOL 仿真结果叠加对比
   - 计算误差并分析原因

3. **关节反力分析** (20min)
   - 提取各关节的反作用力
   - 分析最大受力位置（曲柄转角）
   - 这对机构强度设计有什么指导意义？

4. **动画生成** (10min)
   - 创建机构运动的动画
   - 使用 `Results → Animation` 导出 GIF 或 AVI 文件

**预期产出**:
- 滑块运动学曲线（位移、速度、加速度）
- 与理论解的对比验证报告
- 关节反力-时间曲线
- 机构运动动画

**自检清单**:
- [ ] 提取了完整的运动学参数
- [ ] 与理论解对比误差可接受
- [ ] 分析了关节反力分布
- [ ] 生成了运动动画

---

### 第 25 天：MATLAB LiveLink 核心函数

**学习目标**: 系统学习 MATLAB LiveLink 的核心函数和工作流程。

**具体活动**:

1. **连接与基本操作** (30min)

   ```matlab
   % 启动连接
   mphstart;
   
   % 加载模型
   model = mphload('slider_crank_base.mph');
   
   % 新建模型
   model = mphnew('Model');
   
   % 保存模型
   mphsave(model, 'new_model.mph');
   
   % 获取模型信息
   mphmodel(model);
   mphpysics(model);
   mphstudy(model);
   ```

2. **参数操作** (20min)

   ```matlab
   % 设置参数
   model.param.set('r', '0.15');
   model.param.set('omega', '2*pi');
   
   % 获取参数值
   val = model.param.get('r');
   
   % 批量设置
   params = {'r', '0.15'; 'L', '0.5'; 'omega', '2*pi'};
   model.param.set(params);
   ```

3. **运行与结果提取** (30min)

   ```matlab
   % 运行研究
   model.study('std1').run;
   
   % 提取全局结果
   t = mphglobal(model, 't');
   x = mphglobal(model, 'comp1.mbd.u_rm4_1');  % 滑块 x 位移
   
   % 提取指定点结果
   data = mphinterp(model, 'comp1.u', 'coord', [0; 0; 0]);
   
   % 评估表达式
   v = mphglobal(model, 'd(comp1.mbd.u_rm4_1,t)');  % 速度
   
   % 生成并导出图
   mphplot(model, 'pg1', 'rangenumber', 1);
   mphexport(model, 'fig.png');
   ```

4. **常见错误处理** (20min)
   - `mphglobal` 返回为空 → 检查表达式名称
   - 连接失败 → 检查版本兼容性
   - 求解失败 → 捕获异常并调试

**预期产出**:
- 能独立使用 LiveLink 完成加载、参数设置、求解、结果提取全流程
- `scripts/livelink_intro.m` 脚本

**自检清单**:
- [ ] 能连接 COMSOL 并加载模型
- [ ] 会设置和获取参数
- [ ] 能运行研究并提取结果
- [ ] 会生成和导出图

---

### 第 26 天：使用 LiveLink 进行参数化研究

**学习目标**: 使用 MATLAB 脚本进行系统的参数化扫描和分析。

**具体活动**:

1. **单参数扫描脚本** (40min)

   ```matlab
   % 扫描曲柄长度对滑块行程的影响
   model = mphload('slider_crank_base.mph');
   
   r_values = 0.05:0.025:0.25;  % 曲柄长度范围
   strokes = zeros(size(r_values));
   
   for i = 1:length(r_values)
       model.param.set('r', num2str(r_values(i)));
       model.study('std1').run;
       
       x = mphglobal(model, 'comp1.mbd.u_rm4_1');
       strokes(i) = max(x) - min(x);  % 滑块行程
       
       fprintf('r = %.3f m, stroke = %.4f m\n', r_values(i), strokes(i));
   end
   
   % 绘制结果
   figure;
   plot(r_values, strokes, 'b-o', 'LineWidth', 2);
   xlabel('Crank Length r (m)');
   ylabel('Slider Stroke (m)');
   title('Effect of Crank Length on Slider Stroke');
   grid on;
   ```

2. **连比扫描与分析** (40min)

   ```matlab
   % 扫描连杆长度对运动特性的影响
   L_values = 0.3:0.05:0.8;
   max_vel = zeros(size(L_values));
   max_acc = zeros(size(L_values));
   
   for i = 1:length(L_values)
       model.param.set('L', num2str(L_values(i)));
       model.study('std1').run;
       
       x = mphglobal(model, 'comp1.mbd.u_rm4_1');
       v = mphglobal(model, 'd(comp1.mbd.u_rm4_1,t)');
       a = mphglobal(model, 'd(d(comp1.mbd.u_rm4_1,t),t)');
       
       max_vel(i) = max(abs(v));
       max_acc(i) = max(abs(a));
   end
   
   % 双 y 轴图
   figure;
   yyaxis left;
   plot(L_values, max_vel, 'b-o', 'LineWidth', 2);
   ylabel('Max Velocity (m/s)');
   yyaxis right;
   plot(L_values, max_acc, 'r-s', 'LineWidth', 2);
   ylabel('Max Acceleration (m/s^2)');
   xlabel('Connecting Rod Length L (m)');
   title('Effect of Rod Length on Kinematics');
   legend('Max Velocity', 'Max Acceleration');
   grid on;
   ```

3. **多参数组合扫描** (30min)
   - 使用嵌套循环扫描 $(r, L)$ 组合
   - 创建滑块行程的等高线图
   - 分析最优的 $r/L$ 比值

**预期产出**:
- `scripts/slider_crank_parametric.m` 脚本
- 参数扫描结果图表
- 最优参数分析

**自检清单**:
- [ ] 完成了单参数扫描脚本
- [ ] 完成了多参数组合扫描
- [ ] 生成了结果图表
- [ ] 分析并总结了参数影响规律

---

### 第 27 天：理论深化

**学习目标**: 深入学习机构的运动学和动力学分析方法。

**具体活动**:

1. **运动学分析复习** (30min)
   - 平面机构的自由度计算：$F = 3(n-1) - 2J_L - J_H$
   - 曲柄存在的条件（格拉肖夫定理）
   - 运动学正解 vs 逆解

2. **动力学分析** (40min)
   - 牛顿-欧拉方法：
     - 对每个刚体写出力/力矩平衡方程
     - 加入约束方程求解未知力和加速度
   - 虚功原理/拉格朗日方法：
     - 用广义坐标描述系统
     - 自动满足约束方程
   - COMSOL 使用的是哪种方法？

3. **与控制的联系** (20min)
   - 曲柄滑块机械系统的传递函数
   - 通过拉普拉斯变换从运动方程导出传递函数
   - 控制目标：位置控制、速度控制、力控制
   - 如何将 COMSOL 仿真与控制器设计结合？

**推荐阅读**:

- [教材：Theory of Machines and Mechanisms (Uicker)]
- [教材：Robot Modeling and Control (Spong)]
- [COMSOL 博客：State-Space Modeling and Control]

**预期产出**:
- 运动学/动力学理论笔记
- 机构自由度计算练习
- 与控制理论的联系笔记

**自检清单**:
- [ ] 能计算平面机构的自由度
- [ ] 理解运动学正解和逆解
- [ ] 了解牛顿-欧拉和拉格朗日方法
- [ ] 理解与控制的联系

---

### 第 28 天：周末总结

**学习目标**: 回顾本周内容，整理笔记和脚本，规划下周学习。

**具体活动**:

1. **本周回顾** (30min)
   - 回顾第 22-27 天
   - 检查自检清单
   - 重点：曲柄滑块建模、Prismatic Joint、MATLAB LiveLink

2. **模型与笔记整理** (40min)
   - 模型归档到 `models/week04/`
   - 脚本归档到 `scripts/`
   - 笔记归档到 `docs/`

3. **MATLAB LiveLink 知识库** (30min)
   - 整理常用 LiveLink 函数速查表
   - 记录常见错误和解决方案
   - 建立脚本模板库

4. **预习下周** (20min)
   - 阅读 Week05.md
   - 准备多体系统交叉验证材料

**本周交付物清单**:

- [ ] `models/week04/slider_crank_base.mph`
- [ ] `models/week04/slider_crank_param.mph`
- [ ] `scripts/slider_crank_parametric.m`
- [ ] `scripts/livelink_intro.m`
- [ ] `docs/week04_notes.md`
- [ ] 运动学验证报告
- [ ] 参数扫描结果图表
- [ ] README.md 日志更新

**里程碑检查**:

| 检查项 | 完成情况 |
|--------|----------|
| 独立完成曲柄滑块建模 | 🟡 / 🟢 |
| 掌握 Prismatic Joint | 🟡 / 🟢 |
| 与理论运动学对比验证 | 🟡 / 🟢 |
| 掌握 MATLAB LiveLink 核心函数 | 🟡 / 🟢 |
| 能编写参数扫描脚本 | 🟡 / 🟢 |
| 理解机构运动学/动力学理论 | 🟡 / 🟢 |
