---
title: 第二阶段架构方案
parent: 项目与架构
nav_order: 4
last_modified_date: 2026-12-10
description: 第二阶段架构方案 v0.7（纸面方案）：模块划分、接口、自有工程目录、5 项决策展开与 M0–M3 里程碑；M0–M3 均未开工，开工逐项需批准
---

# 第二阶段架构方案<br>（决策已确认，方案待批准开工）
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .warning }
> **本页性质：纸面方案。M0–M3 均未开工，开工逐项需批准。**
>
> - 版本 v0.7（采纳第二轮审视改动；含瑕疵修正），<span class="nowrap">2026-12-10</span>（Asia/Shanghai, UTC+8）。
> - 5 项决策已由用户确认（<span class="nowrap">2026-12-09</span>）；第二轮审视的 9 条改动已由用户采纳（<span class="nowrap">2026-12-10</span>）【用户确认】。
> - 确认的是方案选择，不等于技术细节已在本机验证；仍是【未验证】的技术点保留【未验证】标签。
> - 本页不是动力学 / 完整曲线 / 许可证通过，也不表示阶段 2 已经开始。

## 一行结论 {#stage2-summary}

**先建自有工程 `usv-sim`（从工程副本派生、原版只读），用「接口先行 + 可替换模块」的方式，先跑通「自有船体 + 简化 3-DOF 动力学 + ROS 2 推力控制闭环」，再逐个替换模块**【方案建议】【未验证】。

- **范围（做）**
  - 写清模块划分与接口（对应路线图阶段 2 交付「接口文档与可替换模块」）；
  - 自有工程目录与派生规则；
  - 最小可运行系统 M0–M3 的验收现象；
  - 5 项决策的记录与展开。
- **非目标（不做）**
  - 不追求动力学精度、完整推进曲线、传感器标定（仍按 <span class="nowrap">2026-12-07</span> 推迟）；
  - 不做长时间训练，不做实艇；
  - 不升级 Unity / HDRP / ROS 2 版本（沿用锁定版本）；
  - 不把任何第三方框架（MARUS、ML-Agents、Isaac Lab 等）当成项目目标；
  - 不改官方 Prefab、官方场景、锁定提交。

---

## 总体框图 {#stage2-diagrams}

- **网页用竖排 SVG**；16:9 横排版供幻灯片用，见下载。
- **下载**：[竖排 SVG]({{ '/assets/images/stage2-architecture-20261210/stage2-architecture.svg' | relative_url }}) · [竖排 PNG（2 倍）]({{ '/assets/images/stage2-architecture-20261210/stage2-architecture.png' | relative_url }}) · [16:9 SVG（幻灯片）]({{ '/assets/images/stage2-architecture-20261210/stage2-architecture-16x9.svg' | relative_url }}) · [16:9 PNG（幻灯片）]({{ '/assets/images/stage2-architecture-20261210/stage2-architecture-16x9.png' | relative_url }})

<figure class="stage2-fig">
  <a href="{{ '/assets/images/stage2-architecture-20261210/stage2-architecture.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/stage2-architecture-20261210/stage2-architecture.svg' | relative_url }}" alt="第二阶段总体架构（v0.7）">
  </a>
  <figcaption>点击图片查看原尺寸</figcaption>
</figure>

**怎么读总体图**

- **分层**（从上到下）
  - 训练与评估层：`ITrainingEnv`（Gymnasium 主线，ML-Agents 候选）、`usv_eval`；
  - ROS 2 层：`usv_nav` / `usv_control` / `usv_perception` / `usv_logging`，加话题总线 `/usv`；
  - 接口与桥接层：`IRosBridge` 及其传输实现；
  - Unity 仿真层：推进、传感器、TF 与时钟、环境、船体与动力学；
  - 右侧：实艇部署层（阶段 3）、`Assets/InternalOnly/`（缺口项隔离）。
- **颜色**
  - 蓝：自研；
  - 绿：借用的 Apache-2.0 代码；
  - 红橙：InternalOnly 缺口项（含缺口的模块带红色「缺口」标签）；
  - 灰：外部（ML-Agents、Gymnasium、ROS 2、实艇）。
- **线型**
  - 实线：数据流，标注话题名或接口名；
  - 虚线：计划 / 候选，还没启用。
- **关键设计**：ROS 2 侧只认话题，不关心对面是仿真还是实艇。

---

## M1 推力闭环图 {#stage2-m1-diagram}

- **内容**：控制器 → 推力话题 → 桥接 → 推进 → 动力学 → `/usv/odom`、`/tf`、`/clock` 回传
- **下载**：[竖排 SVG]({{ '/assets/images/stage2-architecture-20261210/m1-control-loop.svg' | relative_url }}) · [竖排 PNG（2 倍）]({{ '/assets/images/stage2-architecture-20261210/m1-control-loop.png' | relative_url }}) · [16:9 SVG（幻灯片）]({{ '/assets/images/stage2-architecture-20261210/m1-control-loop-16x9.svg' | relative_url }}) · [16:9 PNG（幻灯片）]({{ '/assets/images/stage2-architecture-20261210/m1-control-loop-16x9.png' | relative_url }})
- **16:9 版**：v0.7 瑕疵修正后为原生 16:9（1920×1080），框线与字形等比；此前（Q09）是由竖排图横向拉伸得到。

<figure class="stage2-fig">
  <a href="{{ '/assets/images/stage2-architecture-20261210/m1-control-loop.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/stage2-architecture-20261210/m1-control-loop.svg' | relative_url }}" alt="M1 推力闭环数据流（v0.7）">
  </a>
  <figcaption>点击图片查看原尺寸</figcaption>
</figure>

---

## 第二轮审视与用户采纳 {#stage2-review}

- **审视**：<span class="nowrap">2026-12-10</span>（Asia/Shanghai）第二轮审视，共 10 条：高 4 · 中 4 · 低 2。
- **采纳**：<span class="nowrap">2026-12-10</span>（Asia/Shanghai）用户回复「同意，请继续」，采纳其中 9 条改动（Q01–Q08、Q10）【用户确认】；其中正文 7 处标签由【方案建议】改为【用户确认】。
- **v0.7 瑕疵修正**：<span class="nowrap">2026-12-10</span> 用户回复「请修改所有瑕疵」，Q09 随之改完，按该指示执行，属【用户确认】范围内的修正；全部 10 条已处理。

| # | 位置 | 问题（一句话） | 级别 | 状态 |
| --- | --- | --- | --- | --- |
| Q01 | <span class="nowrap">§模块 / §话题</span> | <code class="nowrap">/usv/odom</code> 发布者前后不一致 | 高 | 已改；用户已采纳 <span class="nowrap">2026-12-10</span> |
| Q02 | §话题 | 话题表缺 <code class="nowrap">/usv/sim/step</code> | 高 | 已改；用户已采纳 <span class="nowrap">2026-12-10</span> |
| Q03 | <span class="nowrap">§话题 / §训练接口</span> | <code class="nowrap">reset</code> 写「或 <code class="nowrap">std_srvs/Trigger</code>」，但 Trigger 不能带 seed | 高 | 已改；用户已采纳 <span class="nowrap">2026-12-10</span> |
| Q04 | §训练接口 | 锁步没说 Unity 在两次 <code class="nowrap">step</code> 之间是否自己往前跑 | 高 | 已改；用户已采纳 <span class="nowrap">2026-12-10</span><br>（仍【未验证】） |
| Q05 | <span class="nowrap">§话题 / §训练接口</span> | 看门狗 0.5 s 与锁步每步 N 个仿真步的关系没写 | 中 | 已改；用户已采纳 <span class="nowrap">2026-12-10</span><br>（N 取值与二选一仍「M3 开工前定」） |
| Q06 | §话题 | <code class="nowrap">/clock</code> 写成由适配器发布，换桥接后谁发没说 | 中 | 已改；用户已采纳 <span class="nowrap">2026-12-10</span> |
| Q07 | 框图竖排 | 实艇两行说明压在虚线框下边，出框 | 中 | 框图已改；用户已采纳 <span class="nowrap">2026-12-10</span> |
| Q08 | 框图 M1 | Unity 层左下 / 右下空白；验收面板底部空白 | 中 | 框图已改；用户已采纳 <span class="nowrap">2026-12-10</span> |
| Q09 | <span class="nowrap">框图 M1 16:9</span> | 由竖排横向拉伸得到，框线横向比纵向宽约 10% | 低 | 已改（v0.7 瑕疵修正） |
| Q10 | <span class="nowrap">框图 / 正文</span> | 话题名前缀不统一；配置一节「真值」一词与仿真真值混用 | 低 | 已改；用户已采纳 <span class="nowrap">2026-12-10</span> |

**表下详单**
{: .no_toc }

- **Q01 `/usv/odom` 发布者**
  - M1–M2：唯一发布者 = Unity 侧 TF 与时钟模块，经 `IRosBridge` 发出（仿真真值）；
  - `usv_nav` 接入估计器前不发布，避免同一话题两个发布者；
  - 以后由 `usv_nav` 发布估计值，Unity 只保留 `/usv/ground_truth/pose`【未验证】。
- **Q02 `/usv/sim/step`**：话题表新增自定义服务 `usv_interfaces/srv/SimStep`；请求 `steps`（uint32，= N）；响应返回推进后的仿真时间。
- **Q03 `reset` 服务类型**：定为自定义 `usv_interfaces/srv/SimReset`，请求带 `seed`（uint32）和可选起点。
- **Q04 锁步期间 Unity 的推进方式**【未验证】
  - 进入锁步模式后，Unity 暂停自由推进（`Time.timeScale = 0` 或自管循环不调用）；
  - 只在收到 `/usv/sim/step` 时推进 N 步。
- **Q05 看门狗与锁步**
  - 推进模块在 `/usv/sim/step` 的每个固定仿真步都检查超时；
  - 要求 N × 0.02 s < 0.5 s，即 N ≤ 24；建议 N = 5（0.1 s）；
  - 或由锁步服务在每个固定仿真步刷新一次指令时间戳；
  - 两条任选其一，**M3 开工前定**（N 取值与选哪条都未定）。
- **Q06 `/clock` 的来源**
  - `ISimClock` 是唯一时间源，桥接只负责传输；
  - 换 ros2-for-unity 或 ROS-TCP-Connector 后，由 Unity 侧按 `ISimClock` 发布 `/clock`【未验证】。
- **Q07 / Q08 框图**：实艇两行说明移入实艇框内；M1 环境改为通栏横条；M1 验收条目在面板内均匀分布。
- **Q10 用语与话题前缀**：两版话题总线统一为完整话题名；竖排箭头标签 `/odom` 改为 `/usv/odom`；配置一节「唯一真值来源」改为「唯一参数来源」。

---

## 模块划分 {#stage2-modules}

> 许可证口径按方案 C（<span class="nowrap">2026-12-09</span> 用户裁定）【用户确认】。「缺口」= 仅内部科研使用，不对外分发。

| 模块 | 接口 / 包 | 来源 | 缺口 |
| --- | --- | --- | --- |
| 船体 Hull | — | 自有 | 无 |
| 动力学 | `IVesselDynamics` | 自有 | 无 |
| 推进 | `IPropulsion` | 借 MARUS 改造 | 有 |
| 环境 | `IEnvironment` | 自有，先平静水面 | 无 |
| 传感器 | `ISensor` | 借 MARUS + 自有噪声层 | 有 |
| TF 与时钟 | `ISimClock` | 自有 | 无 |
| 桥接 | `IRosBridge` | 近期借 MARUS gRPC | 有 |
| 控制 | `usv_control` | 自有 | 无 |
| 导航 / 估计 | `usv_nav` | 自有，后定 | 无 |
| 感知 | `usv_perception` | 空壳 | — |
| 记录 | `usv_logging` | rosbag2 + 自有 | 无 |
| 训练接口 | `ITrainingEnv` | 自有，Gymnasium 主线 | 无 |
| 测试评估 | `usv_eval` | 自有，参考 VRX | 无 |
| 示例模型与材质 | — | 借 MARUS 示例 | 有，整体 |

**表下详单**
{: .no_toc }

- **动力学 `IVesselDynamics`**：自有 C#，按 Fossen 3-DOF 公式写；参考 PythonVehicleSimulator `otter.py` 做数值对照（参考库 MIT【官方】）；可替换：3-DOF ↔ 6-DOF ↔ MARUS `BoatPhysics` 包装。
- **推进 `IPropulsion`**：借 MARUS `Thruster` / `ThrusterController` 结构改造（Apache-2.0，可改，须标改动）；缺口：T200 曲线数据。
- **环境 `IEnvironment`**：M1–M3 平静水面（自有）；阶段 3 接 HDRP 内置 Water System【用户确认】【未验证】。
- **传感器 `ISensor`**：借 `marus2-sensors`（逻辑）+ 自有噪声层；缺口：`RNG_CS.compute` 无许可头。
- **桥接 `IRosBridge`**：M1–M2 用 MARUS gRPC + `marus2_ros_adapter`【用户确认】；ros2-for-unity 限时试验；ROS-TCP-Connector 作退路。缺口：gRPC 生成代码 `marus2-proto` 与 Python proto、YetAnotherHttpHandler。
- **导航 / 估计 `usv_nav`**
  - M1–M2：不发布 `/usv/odom`；此时 `/usv/odom` 由 Unity 经桥接发布仿真真值【用户确认】（<span class="nowrap">2026-12-10</span>）；
  - 以后：接入 `robot_localization` 等估计器后，改由 `usv_nav` 发布 `/usv/odom`，Unity 只保留 `/usv/ground_truth/pose`【用户确认】（<span class="nowrap">2026-12-10</span>）【未验证】。

---

## 接口 {#stage2-interfaces}

### 坐标与单位

- **ROS 世界系（短距）**：ENU——X 东、Y 北、Z 天；右手系【官方】REP-103。
- **ROS 机体系**：FLU——x 前、y 左、z 上【官方】REP-103。
- **帧树**：`map → odom → usv/base_link → 各传感器帧`【官方】REP-105。
- **偏航符号**：右手定则；俯视逆时针为正【官方】REP-103。
  - 双桨差动：只推左桨 → 顺时针转 → ω_z < 0（船头向右），M1 验收按此判定。
- **Unity**：左手系，y 向上；全部换算只在桥接层（`FrameConvert.cs`）做一次【方案建议】。
  - 位置（【方案建议】【未验证】）：ROS (x, y, z) = Unity (z, −x, y)；
  - 姿态四元数换算候选、角速度换算候选【方案建议】【未验证】：只做了纸面数值核对，未在 Unity 实测；M1 前做 `FrameConvert.cs` 单元测试。
- **Fossen 内部系**：对外接口一律 FLU/ENU；若内部暂用 NED，转换锁在动力学模块内【方案建议】。
- **单位**：SI——米、秒、弧度、牛顿、牛·米；不用 kgf【方案建议】。

### ROS 2 话题（初版，命名空间 `/usv`）

| 话题 | 类型 | 方向 | 单位 / 说明 |
| --- | --- | --- | --- |
| <code class="softwrap">/<wbr>usv/<wbr>thrusters/<wbr>left/<wbr>thrust</code> | <code class="softwrap">std_msgs/<wbr>Float64</code> | <span class="nowrap">ROS → Unity</span> | N，正向前；命名参照 VRX【官方】 |
| <code class="softwrap">/<wbr>usv/<wbr>thrusters/<wbr>right/<wbr>thrust</code> | <code class="softwrap">std_msgs/<wbr>Float64</code> | <span class="nowrap">ROS → Unity</span> | N |
| <code class="softwrap">/<wbr>usv/<wbr>cmd_pwm</code> | <code class="softwrap">std_msgs/<wbr>Float32MultiArray</code> | <span class="nowrap">ROS → Unity</span> | −1…1，兼容旧 <code class="softwrap">/<wbr>marus_boat/<wbr>pwm_out</code> 习惯（可选） |
| <code class="softwrap">/<wbr>usv/<wbr>odom</code> | <code class="softwrap">nav_msgs/<wbr>Odometry</code> | <span class="nowrap">Unity → ROS</span> | <code class="softwrap">frame_id=odom</code>，<code class="softwrap">child_frame_id=usv/<wbr>base_link</code>；M1 为仿真真值 |
| <code class="softwrap">/<wbr>usv/<wbr>ground_truth/<wbr>pose</code> | <code class="softwrap">geometry_msgs/<wbr>PoseStamped</code> | <span class="nowrap">Unity → ROS</span> | 只给测试用，控制器不许订阅 |
| <code class="softwrap">/<wbr>usv/<wbr>gnss/<wbr>fix</code> | <code class="softwrap">sensor_msgs/<wbr>NavSatFix</code> | <span class="nowrap">Unity → ROS</span> | 度 / 米 |
| <code class="softwrap">/<wbr>usv/<wbr>imu/<wbr>data</code> | <code class="softwrap">sensor_msgs/<wbr>Imu</code> | <span class="nowrap">Unity → ROS</span> | rad/s、m/s²；静止 z≈+9.81（比力，REP-145【官方】） |
| <code class="softwrap">/<wbr>usv/<wbr>lidar/<wbr>points</code> | <code class="softwrap">sensor_msgs/<wbr>PointCloud2</code> | <span class="nowrap">Unity → ROS</span> | 米 |
| <code class="softwrap">/<wbr>tf</code>、<code class="softwrap">/<wbr>tf_static</code> | <code class="softwrap">tf2_msgs/<wbr>TFMessage</code> | <span class="nowrap">Unity → ROS</span> | 静态传感器外参走 <code class="softwrap">/<wbr>tf_static</code> |
| <code class="softwrap">/<wbr>clock</code> | <code class="softwrap">rosgraph_msgs/<wbr>Clock</code> | <span class="nowrap">Unity → ROS</span> | 时间源 <code class="softwrap">ISimClock</code>；M1–M2 由 MARUS 适配器转发【代码审查】；示例工程是否已启用【未验证】；节点设 <code class="softwrap">use_sim_time:=true</code> |
| <code class="softwrap">/<wbr>usv/<wbr>sim/<wbr>reset</code> | 服务（自定义 <code class="softwrap">usv_interfaces/<wbr>srv/<wbr>SimReset</code>） | <span class="nowrap">ROS → Unity</span> | 请求带 <code class="softwrap">seed</code>（uint32）和可选起点；不用 <code class="softwrap">std_srvs/<wbr>Trigger</code>【用户确认】（<span class="nowrap">2026-12-10</span>） |
| <code class="softwrap">/<wbr>usv/<wbr>sim/<wbr>step</code> | 服务（自定义 <code class="softwrap">usv_interfaces/<wbr>srv/<wbr>SimStep</code>） | <span class="nowrap">ROS → Unity</span> | 请求 <code class="softwrap">steps</code>（uint32，= N）；响应返回推进后的仿真时间；锁步用【用户确认】（<span class="nowrap">2026-12-10</span>） |

**表下详单**
{: .no_toc }

- **`/usv/odom` 发布者**【用户确认】（<span class="nowrap">2026-12-10</span>）
  - M1–M2：只有一个发布者，即 Unity 侧 TF 与时钟模块，经 `IRosBridge` 发出（仿真真值）；
  - `usv_nav` 接入估计器之前不发布。
- **看门狗**：推力指令超过 **0.5 s 仿真时间** 没更新，推进模块自动归零【方案建议】。
  - 时钟源：`ISimClock`（仿真时间），不用墙钟；
  - 仿真暂停或未推进时：不累计超时，不归零；
  - 锁步：每个固定仿真步都检查超时；N × 0.02 s < 0.5 s，即 N ≤ 24，建议 N = 5（0.1 s）；或由锁步服务在每个固定仿真步刷新一次指令时间戳；
  - 两条任选其一，**M3 开工前定**【用户确认】（<span class="nowrap">2026-12-10</span>）；
    - 说明：确认的是这一做法；选哪条与 N 取值（建议 N = 5）仍未定。
- **仿真时钟**
  - 时间源：`ISimClock`（Unity 内唯一时间源）；桥接只负责把时间送到 ROS 2 的 `/clock`【用户确认】（<span class="nowrap">2026-12-10</span>）；
  - MARUS gRPC 路径：`marus2_ros_adapter` 的 `SimulationControl` 发布 `/clock`【代码审查】；
  - 换成 ros2-for-unity 或 ROS-TCP-Connector 后：由 Unity 侧按 `ISimClock` 发布 `/clock`【用户确认】（<span class="nowrap">2026-12-10</span>）【未验证】；
  - 当前示例工程是否默认启用该服务【未验证】。
- **QoS**：指令用 RELIABLE；点云用 BEST_EFFORT【方案建议】【未验证】。

### Unity 内 C# 接口边界

- **`IVesselDynamics`**：输入「力 / 力矩 + 环境」，输出「速度、位姿」。
  - 实现 A：`Fossen3DofDynamics`（自有；定步长积分；**不靠 PhysX**）；
  - 实现 B：`RigidbodyDynamics`（PhysX 刚体 + 阻尼力），阶段 2 非主线。
- **`IPropulsion`**：`SetCommand(float[] cmd)` → `GetWrench()`；实现 A 线性推力（`F = k·u`，饱和 `±T_max`）；T200 属 InternalOnly。
- **`IEnvironment`**：`Sample(position, time)` → 水面高度、流速、风速。
- **`ISensor`**：`Rate`、`FrameId`、`Sample(state, time)`；噪声单独 `INoiseModel`。
- **`ISimClock`**：唯一时间源；所有传感器时间戳都从这里取。
- **`IRosBridge`**：`Publish(topic, msg)` / `Subscribe(topic, cb)`。
- **`ITrainingEnv`**：`Reset(seed)` / `Step(action)` → 观测、奖励、结束标志。
  - 实现 A（主线）：Gymnasium 环境，Python 侧，走 ROS 2 话题【用户确认】；
  - 实现 B（后期候选）：ML-Agents 4.0，直连 Unity，Python 3.10 独立环境。
- **规则**【方案建议】：模块之间只通过接口通信；接口放在独立程序集 `Usv.Interfaces.asmdef`，该程序集不得引用 InternalOnly。

### 配置与版本

- **船与模块参数**：YAML 文件（与 ROS 2 参数文件同格式）【方案建议】。
  - 阶段 1 表观阻尼 α₁=0.687653、α₂=0.477850 只能当「未验证初值」写入，并在文件里注明。
- **场景配置**：`config/scenarios/*.yaml`（起点、风浪、时长、随机种子）。
- **Unity 内**：ScriptableObject 只当 YAML 的载入结果，YAML 是唯一参数来源（「参数」指船与场景配置，不是仿真真值）。
- **接口版本号**：`interface_version: 0.1.0`；改话题名 / 类型 / 单位 → 主版本 +1；加字段 → 次版本 +1。
- **自有工程 git 标签**：`m0`、`m1` …（每个里程碑验收后打）。

---

## 自有工程目录与派生规则 {#stage2-repo}

- **单仓**【方案建议】：Unity + `ros2_ws` + `training` + `docs` 放同一 git 仓，接口版本一起打标签。

```
usv-platform/
├── unity/usv-sim/                 # 自有 Unity 工程
│   ├── Assets/Usv/                # 全部自有代码与资产（Interfaces / Dynamics / Propulsion …）
│   ├── Assets/ThirdParty/Apache/  # 借来并改过的 MARUS Apache 文件
│   └── Assets/InternalOnly/       # 方案 C 缺口项，仅内部使用
├── ros2_ws/src/                   # usv_interfaces / usv_bringup / usv_control / usv_nav …
├── training/                      # Gymnasium 环境（Python 3.12，经 ROS 2 话题）
├── config/                        # vessels / scenarios
├── docs/                          # interfaces.md / environment.md / NOTICE-INVENTORY.md
└── tools/                         # hash_check.sh / derive_from_copy.sh / check_internal_only.sh
```

- **怎么从副本派生**【方案建议】【未验证】
  1. 先记下原版三份文件的 SHA256（已知锁定值）；
  2. 把示例工程整体复制到新目录；
  3. 新目录里改工程名，删掉不需要的示例场景；
  4. 只把要借的 MARUS 文件挪进 `Assets/ThirdParty/Apache/`；
  5. 再算一次原版三份文件的 SHA256，必须完全一致。
  - 原版从此只读；建议给原版目录加只读权限，需要用户同意。
- **改过的 Apache 文件怎么标**【方案建议】
  - 保留原文件头的版权与许可证声明；加一行 `// Modified by Ning Wang, 2026-xx-xx: <改了什么>`；
  - 根目录 `NOTICE` 汇总借用的声明；`docs/NOTICE-INVENTORY.md` 列表：文件 → 上游仓库 → 上游提交 → 是否改过。
- **缺口项怎么隔离**【方案建议】
  - 全部放 `Assets/InternalOnly/`，写明「方案 C 缺口，不得对外分发」；
  - 自有代码不得依赖 InternalOnly 的类型（用 asmdef 引用关系强制）；
  - `tools/check_internal_only.sh` 扫构建产物与引用图，发现依赖就报错。

---

## 决策记录与展开 {#stage2-decisions}

| # | 决策 | 结论 | 状态 |
| --- | --- | --- | --- |
| 1 | 桥接 | M1–M2 用 MARUS gRPC，并行试 ros2-for-unity | 【用户确认】（<span class="nowrap">2026-12-09</span>） |
| 2 | 训练接口 | Gymnasium 走 ROS 2 话题 | 【用户确认】（<span class="nowrap">2026-12-09</span>） |
| 3 | Unity 版本 | 阶段 2 锁 6000.5.11f1 | 【用户确认】（<span class="nowrap">2026-12-09</span>） |
| 4 | 自有许可证 | Apache-2.0，仓库先私有 | 【用户确认】（<span class="nowrap">2026-12-09</span>） |
| 5 | 水面 | HDRP Water System + 自有波浪力 | 【用户确认】（<span class="nowrap">2026-12-09</span>） |

**表下详单**
{: .no_toc }

- **决策 1 桥接**
  - M1–M2 继续用 MARUS gRPC（:30052）+ `marus2_ros_adapter`；所有 Unity 代码只调 `IRosBridge`；
  - 同时做一次限时试验（≤1 天）：独立空工程里编 ros2-for-unity（Jazzy PR 版）；成功 → M3 之后换传输；失败 → 退到 ROS-TCP-Connector；
  - 试验本身要另行批准（会在本机新建空工程、编译）。
- **决策 2 训练接口：M3 主路径为锁步（非纯实时）**【方案建议】
  1. `reset(seed)` → 调 `/usv/sim/reset`，按 seed 置位姿与随机源；
  2. `step(action)` → 发推力话题 → 调 `/usv/sim/step`（推进 N 个固定仿真步）→ 读观测算奖励；
     - 做法：进入锁步模式后，Unity 暂停自由推进，只在收到 `/usv/sim/step` 时推进 N 步【用户确认】（<span class="nowrap">2026-12-10</span>）【未验证】；
     - N 的取值要同时满足看门狗条件 N × 0.02 s < 0.5 s。
  3. Unity 固定 `FixedUpdate` 步长（建议 0.02 s）；船体动力学走自有积分，不经 PhysX；
  4. M3 可验证：同 seed 两次 ≥200 步轨迹在约定容差内重合。
- **决策 3 Unity 版本**：阶段 2 锁 6000.5.11f1；6.7 LTS（<span class="nowrap">2026-12-09</span> 发布【网页核对】）在阶段 2 结束后再评估。
- **决策 4 自有代码许可证**
  - 自有代码用 Apache-2.0；
  - 其它部分仍各按自己的条款：BSD-3 的 `uuv_sensor_msgs`、MIT 的参考库、Unity 许可下的 HDRP、方案 C 缺口项；
  - 仓库先设私有；本节不是法律意见。
- **决策 5 水面**【未验证】
  - 选 HDRP 内置 Water System，只负责画面和水面高度；水面高度查询需开启 Script Interactions【网页核对】；
  - 波浪力由自有 `IEnvironment` 计算；不选 Crest；
  - M1–M3 用平静水面，阶段 3 再接入水面。

---

## 里程碑 M0–M3 {#stage2-milestones}

> 每个里程碑开工前都要用户批准。「需批准」= 会碰用户机器的动作。验收只写可观察现象与记录。

| 里程碑 | 做什么 | 需批准 |
| --- | --- | --- |
| M0 自有工程建好，原版没动 | 派生 `usv-sim`，建 `ros2_ws` 空包与目录骨架 | 新建目录与复制、原版改只读、<code class="nowrap">colcon build</code> |
| M1 自有船体 + 3-DOF + 推力闭环 | `usv_a.prefab` + `Fossen3DofDynamics` + 线性推进 + 平静水面 | Unity Play、ROS 2 节点、写新 CSV / rosbag |
| M2 传感器 + TF + 仿真时钟 | GNSS / IMU（先无噪声）+ `/tf` + `/clock` | 同 M1；正式 `ros2 topic hz` 对照另批 |
| M3 训练接口冒烟（锁步） | `ITrainingEnv` 简单任务（例：驶向 20 m 外目标） | 系统 Py3.12 venv、装 `gymnasium`、启用仿真推进服务 |

**表下详单：验收现象**
{: .no_toc }

- **M0**
  - `tools/hash_check.sh` → 三行均为锁定 SHA256；
  - Hub 打开 `usv-sim`，Console 无新增红色错误；
  - <code class="nowrap">colcon build</code> 成功；`ros2 pkg list | grep usv_` 列出新包。
- **M1**
  - 左右各 +10 N、持续 ≥5 s：船沿机体 +x 前进；`/usv/odom` 的 v_x 与推力同号，5 s 内由增大转为趋稳；
  - 只推左桨 +10 N、右桨 0：船头向右转；`ω_z < 0`（ENU/FLU）；
  - 停发后按仿真时间 0.5 s：推力归零，速度幅值单调下降；
  - 同输入、同 seed 跑两次：两条 `/usv/odom` 轨迹基本重合；
  - 不判：绝对速度误差、推进曲线真实性。
- **M2**
  - `tf2_echo odom usv/base_link` 随船变化；
  - 暂停 Play：`/clock` 停止增长；
  - 静止 IMU：`linear_acceleration.z ≈ +9.81` m/s²（比力，REP-145【官方】）；
  - 若 IMU 消息头间隔仍约 0.040 s（≈25 Hz）而设定 100 Hz，记入已知现象，不作为 M2 失败条件。
- **M3**
  - 同 seed 连续两次各 ≥200 步：无异常退出；终点位姿差在约定容差内；
  - `reset` 后回到起点；不同 seed 起点不同；
  - 距目标误差总体下降：末段平均距离 < 初始距离的 50%；终点距离 < 阈值；
  - 容差与阈值写进 `config/scenarios/m3_smoke.yaml`，M3 开工前由用户确认。

---

## 遗留事项 {#stage2-open-items}

- **待批准**
  - 5 项决策均已确认（<span class="nowrap">2026-12-09</span>）；第二轮审视 9 条改动已采纳（<span class="nowrap">2026-12-10</span>）；确认的是选择，不等于技术细节已验证；
  - 每个里程碑（M0–M3）和桥接限时试验，开工前都要用户批准。
- **仍未定**
  - 锁步每步步数 N（建议 N = 5）与看门狗二选一：M3 开工前定。
- **仍是【未验证】**
  - 当前示例工程是否已接 `SimulationControl` 并发布 `/clock`；
  - Unity↔ROS 四元数 / 角速度换算的本机单元测试；
  - Gymnasium 锁步容差与端到端时延；
  - 锁步模式下 Unity 暂停自由推进、只按 `/usv/sim/step` 前进；
  - MARUS gRPC 能否支持「按请求推进 N 步」而不是连续推进；
  - HDRP 17.5 水面高度查询与遮罩影响；
  - ros2-for-unity 在 Unity 6000.5 + Jazzy 能否编过；
  - 传感器 100 Hz / 约 25 Hz 原因。
- **风险**
  - 缺口项在桥接里最集中：ros2-for-unity 试验失败时，对外发布路线要靠 ROS-TCP-Connector（2022 年后基本停更）【网页核对】；
  - 阶段 1 已知现象（不是修复，也不是验收通过；见 [已知问题清单]({% link docs/issues/known-issues.md %})）：
    - 传感器设定 100 Hz、消息头约 25 Hz；
    - 粉色地形 + Vulkan 水体缓冲警告；
    - 0.20 s PWM 门禁一项暂停：已知现象，规律未定。

---

{: .metadata }
**页面元数据**：文档整理日期 <span class="nowrap">2026-12-10</span>，Asia/Shanghai（UTC+8）<br>
· **性质**：纸面方案 v0.7；M0–M3 均未开工，开工逐项需批准。<br>
· **来源**：第二阶段架构方案纸面稿 v0.7 与第二轮审视（<span class="nowrap">2026-12-10</span>）。<br>
· **状态**：已发布（<span class="nowrap">2026-12-10</span>，PR #22）；纸面方案，M0–M3 均未开工。
