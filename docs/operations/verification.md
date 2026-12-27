---
title: 已有验证结果
parent: 运行与验收
nav_order: 3
last_modified_date: 2026-12-09
---

# 已有验证结果
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 已有验证记录

| 项目 | 证据摘要 | 边界 | 状态 |
| --- | --- | --- | --- |
| 连接 | 首次 Ping 成功；两次收到完整 `NavSatFix` | 仅通道与消息可达，不是定位精度 | 已验证 |
| 推进求值与施力 | 调用链、请求清零与若干离散点已记录（[详见下方](#detail-ver-thrust-eval)） | 不是完整 *C*(*u*)，也不是动力学 | 调用链已验证；离散点已记录 |
| 本地键盘 | `ASVPrimitiveController` 直接改 `Transform`，WASD 有效 | 非物理路径；需焦点与 `activeAgent` | 已验证 |
| 艇体速度 / 位移 | 已记录测试场景速度与位移，含短脉冲与持续施力窗（[详见下方](#detail-ver-hull-motion)） | 仅测试场景；不评价动力学精度 | 已记录（本机实测；精度未评价） |
| 推进与转向离散短脉冲 | 三份 CSV 已录多档短脉冲与三零（[详见下方](#detail-ver-pulse)） | 离散点核对，非全曲线 / 动力学验收 | 已记录（精度未评价） |
| 对称持续施力对照（修订） | 窗口规则修订后已录描述性对照（[详见下方](#detail-ver-sustained-force)） | 描述性对照，非动力学 / 曲线验收 | 已记录（非整体验收） |
| IMU / LiDAR 与 TF 树 | 静止已核对；方案 A 仅临时验证（[详见下方](#detail-ver-imu-lidar-tf)） | 仅测试场景、静止与临时挂载 | 已记录（临时验证） |
| 持久化完整 TF 树（副本） | 2026-12-08 副本两轮查到根边（[详见下方](#detail-ver-tf-persist)） | 仅工程副本；官方文件未改动 | 工程副本已验收 |
| GPS 精度 / 频率 / 坐标 | 2026-11-25 已记录三项结论（[详见下方](#detail-ver-gps-accuracy)） | 不得升级为定位已验收 | 已记录（精度无法核验） |
| 步骤记录器局部行为 | 1153 合成记录已审阅达标（[详见下方](#detail-ver-step-recorder)） | 合成记录；非实艇或真实推进验收 | 局部已验证 |
| 记录器 rev-20261202-1220 | 2026-12-02 四道验收达标（[详见下方](#detail-ver-recorder-rev1220)） | 仅一次 Play 实采，仅测试场景 | 已记录（范围有边界） |
| 表观纵荡阻尼辨识 | 干净衰减 136 点与交叉验证（[详见下方](#detail-ver-damping)） | 记录门禁非动力学及格；不回写 Prefab | 已记录（非动力学验收） |
| Stage-1C S6 三轮对照 | 2026-12-07 同一 S6 独立三轮（[详见下方](#detail-ver-s6)） | 验证摘要草稿，非动力学验收 / 结论 | 已记录（PR #15 发布） |
| 开源许可证审计 | 2026-11-29 只读盘点与三类分类（[详见下方](#detail-ver-license)） | 缺口未关闭，不可无条件再分发 | 已记录（存在明确缺口） |
| 许可证裁定（2026-12-09） | 方案 C「分项裁定 + 内部使用」（[详见下方](#license-decision-20261209)） | **不是**许可证已通过，也**不是**可无条件再分发 | 已裁定（用户确认；缺口项仅内部使用） |

### 已有验证记录表详单
{: .no_toc }

- **连接**：首次 Ping 成功；话题 `/marus_boat/gps` 收到完整 `NavSatFix`；2026-11-25 GNSS 抽查再次收到完整消息。

以下为上表中「证据摘要」「边界」两格超过 3 行的各行原文，按原有分段与分句拆成分条；原文未改，表格对应行只保留一行短结论。

#### 推进求值与施力
{: .no_toc #detail-ver-thrust-eval }

- **证据摘要**：
  - **调用链**：输入示例 → 曲线输出 → 换算后的力；同实例 `FixedUpdate` 的 `AddForceAtPosition` 记录到后显式归零。
  - **2026-11-25**：测试场景 CSV 再次记录到同一输入点的请求推力 1.961417 N，并在同一次运行中记录到显式三零。
  - **同日稍后**：离散短脉冲又在 +0.18 / +0.24 / +0.36 / −0.12 以及艏侧 +0.24 处记录到请求推力，并与官方 T200-V16 非加权 Hermite 对照。
  - **2026-11-30**：对称持续施力再次在这些点以及 0.48 / 0.72 / 0.06 / 1.00 处记录到请求推力，有短脉冲对照的档位在 6 位小数上一致。
- **边界**：
  - 只验证调用链、请求清零与若干离散点上的曲线求值，不是完整 *C*(*u*)，也不是动力学。
  - 持续施力对照见 [§对称持续施力对照](#对称持续施力对照)。

#### 艇体速度 / 位移
{: .no_toc #detail-ver-hull-motion }

- **证据摘要**：
  - **2026-11-25**：测试场景已记录到与非零脉冲施力窗对应的前向速度与位移；同一次运行中的显式三零把请求推力清为 0 N，并新开零力保持窗。
  - **同日稍后**：另有多档前向、左右单侧、艏侧与对称倒车的离散短脉冲记录。
  - **2026-11-30**：又记录了约 9.06–9.40 s 的对称持续施力窗口内的前向速度与位移。
  - 运动幅度只作对照，不是通过标准。
- **边界**：
  - 仅测试场景；不评价动力学精度；CSV 不能单独证明刚体名为 `marus_boat`；超时停力不等于清零 `LastForceRequest`。
  - 不得写成动力学已验证或完整曲线已验收。
  - 详见 [§阶段 1 测试场景运动验收](#阶段-1-测试场景运动验收)、[§推进与转向闭环核验](#推进与转向闭环核验) 与 [§对称持续施力对照](#对称持续施力对照)。

#### 推进与转向离散短脉冲
{: .no_toc #detail-ver-pulse }

- **证据摘要**：
  - 同日稍后三份 CSV 记录了对称前向 0.12/0.18/0.24/0.36、左右单侧 0.24、艏侧 0.24 与对称倒车 −0.12，每次后均有显式三零。
  - 通道绑定为 0=左、1=右、2=艏。
  - 请求推力与 T200-V16 离散点对照见专节
- **边界**：
  - 只是短脉冲离散点核对，不是全曲线或动力学精度验收；未做 `[0.12, −0.12, 0]`；`velX` 与 `posX` 的差异未解释清楚。
  - 详见 [§推进与转向闭环核验](#推进与转向闭环核验)

#### 对称持续施力对照（窗口规则修订）
{: .no_toc #detail-ver-sustained-force }

- **证据摘要**：
  - **第 0 段**（2026-11-29 17:50:07 PST（合 2026-11-30 09:50:07 Asia/Shanghai（UTC+8）））：只读核验 `ERRCOUNT=0`，`WARNCOUNT=2`（只记录，不自动改）。
  - **第 1 段**：三次 Play 锁定三份 CSV。
  - **原第 2 段**：在 `HASH_OK` 后按设计打印 `RESULT FAIL_STAGE2_INPUTS`。
  - **窗口规则修订后的生产跑**：打印 `RESULT STAGE2_WINDOW_REV_REPORT`：左右力与已发布短脉冲对照档在 6 位小数上一致，施力窗约 9.06–9.40 s，并记录了末段前向速度与位移。
  - 详见 [§对称持续施力对照](#对称持续施力对照)。
- **边界**：
  - 描述性对照，不是动力学 / 完整曲线 / 许可证通过，也不是当时已把记录器修好。
  - 窗口规则修订是方案变更。
  - 其后 2026-12-02 修订版的本机验收见 [§记录器修订版 rev-20261202-1220](#记录器修订版-rev-20261202-1220)，并不改写本节作为 2026-11-30 记录的原第 2 段失败即停结论。
  - 平台标签为方案建议，用户目视未说明。
  - 未做 `[0.12, −0.12, 0]`。

#### IMU / LiDAR 与 TF 树
{: .no_toc #detail-ver-imu-lidar-tf }

- **证据摘要**：
  - **条件**：2026-11-26 至 2026-11-27，同一测试场景，静止、无推力、不开 Recording、不保存场景。
  - **核对**：`/marus_boat/imu`、`/marus_boat/lidar` 与 `/tf` 的类型、发布者、消息头时间戳间隔、首帧结构与 12.01 s 静止样本。
  - **默认 TF**：源码 / Prefab 只读解释了默认仅 3 条 `/tf` 边、缺少 `map -> marus_boat/base_link` 的原因。
  - **方案 A**：临时在测试场景根实例挂 `TfStreamerGrpc`，6.02 s 内测到第 4 条边，且 `tf2_ros` 全链路 `LOOKUP_OK`；退出 Play 不保存，官方 Prefab 与测试场景 SHA256 与第 0 段一致。
  - 详见 [§IMU / LiDAR 与 TF 树核验](#imu-lidar-tf-树核验)。
- **边界**：
  - 仅测试场景、静止与临时挂载。
  - 不得写成 IMU / LiDAR 已标定或精度已通过，也不得把设定频率写成已测频率。
  - 方案 A 未持久写入官方 Prefab 或已保存测试场景。
  - 相机 / 声呐流、运动态联动与正式 `ros2 topic hz` 均未做。
  - 原始终端全文不作为本站公开附件。

#### 持久化完整 TF 树验收（工程副本）
{: .no_toc #detail-ver-tf-persist }

- **证据摘要**：
  - **2026-12-08**：在工程 `$MARUS_EXAMPLE` 的副本中验收。
  - **副本 Prefab**：`Assets/Prefabs/marus_boat_tf_persist.prefab` 根上添加 `TfStreamerGrpc`。
  - **场景副本**：`Assets/Scenes/ExampleScene_TfPersistAcceptance.unity` 由 `ExampleScene_Stage1MotionAcceptance` 另存，并用 `Prefab → Replace…` 换用副本【用户确认】。
  - **两轮 `tf2_echo`**：第 2 轮在 File → Exit 完全退出 Editor、再从 Hub 重开之后【用户确认】；都查到 `map → marus_boat/base_link` 与 `map → marus_boat/lidar_frame`。
  - 详见 [§持久化完整 TF 树验收（工程副本）](#持久化完整-tf-树验收工程副本)。
- **边界**：
  - 仅工程副本。
  - 官方 Prefab 与官方场景 SHA256 未变，未对官方 Prefab Apply【用户确认】。
  - 不表示动力学 PASS、传感器精度已验证或阶段 1 已关闭。

#### GPS 精度 / 频率 / 坐标
{: .no_toc #detail-ver-gps-accuracy }

- **证据摘要**：
  - 2026-11-25 测试场景已记录三项结论：发布频率与设定不一致（消息头间隔约 0.0400 s，对应约 25.000 Hz，设定为 100 Hz）；坐标系约定已部分核对；数值正确性按当时条件无法核验
- **边界**：
  - 不得把话题有消息、协方差、`isRTK` / 状态枚举，或与同一套 `Unity2Geo` 换算链的互相比对升级为定位已验收。
  - 墙钟接收频率未测到。
  - 详见 [§GNSS / GPS 精度、发布频率与坐标系约定](#gnss-gps-约定核验)

#### 步骤记录器局部行为
{: .no_toc #detail-ver-step-recorder }

- **证据摘要**：
  - **1153**：纯逻辑 196 项检查。
  - **原工程升级**：经升级脚本 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py`（1043→1153，不是其后的记录器修订版 rev-20261202-1220）升级后，当时 GUI Console 记录为编译 0 错误、61 警告且未进入 Play。
  - **隔离工程**：手动阶段与四次自动计划已审阅通过。
- **边界**：
  - 合成记录。
  - 不是真实 `AddForce`、推进器、水动力、ROS、训练或实艇验收。
  - 活动会话直接退出 Editor 的 `OnApplicationQuit` 分支未单测。
  - 该范围说明不否定其后测试场景中的真实施力记录。
  - 这里的 61 个警告是当时 GUI Console 计数，与 2026-12-02 无头编译日志里的 `warning CS*` 行数不是同一证据类型，不能 1:1 对比。
  - 其后修订版见下一行。

#### 记录器修订版 rev-20261202-1220
{: .no_toc #detail-ver-recorder-rev1220 }

- **证据摘要**：
  - **2026-12-02** 本机四道验收均通过：
  1. Ubuntu Mono 纯 C# 508 项检查；
  2. 由 `apply_usv_upgrade_1153_to_1220_rev20261202.py` 在原工程增量应用 3 个 Runtime 源文件；
  3. Unity 6000.5.11f1 无头编译 `error CS*` 为 0；
  4. 一次 Play + ROS2 实采中，启动阶段空 `corrId` 施力行为 0，并写入 6 条 `force_hold_expired`。
  - 详见 [§记录器修订版 rev-20261202-1220](#记录器修订版-rev-20261202-1220)。
- **边界**：
  - 仅一次 Play 实采，仅该测试场景。
  - 不是动力学 / 完整曲线 / 许可证通过，也不表示记录器全部问题已关闭。
  - 未在其他场景、官方 `ExampleScene` 或实艇上核验。
  - CSV 与 CLI 计数差仍待核。
  - 阻尼辨识仍延后。

#### 表观纵荡阻尼辨识（rev-20261202-1220）
{: .no_toc #detail-ver-damping }

- **证据摘要**：
  - **2026-12-02 至 2026-12-03**：
  1. 阶段 A 冻结 8 项对象；
  2. 阶段 B 首轮纵荡套件 `B0`–`B3` 加空跑保留件；首轮因过渡窗过长未能完成正式干净衰减辨识；
  3. 随后定向补采 `B1-0.24`（27 点）与 `B1-0.48`（109 点）通过记录门禁，可选倒车 `B3` 补采记录门禁通过但主口径 `n_clean_coast = 0`；
  4. 正式联合干净衰减 136 点 \(\alpha_1=0.687653\)、\(\alpha_2=0.477850\)、\(c_1=206.2959\)、\(c_2=143.3551\)（\(m=300\,\mathrm{kg}\)）；
  5. 正式双向交叉验证外推 RMSE `0.000235 m/s` / R² `0.999874`、内插 RMSE `0.000020 m/s` / R² `0.999939`。
  - 完整表、配图与两项机理诊断见 [表观纵荡阻尼辨识（rev-20261202-1220）]({% link docs/operations/dynamics-rev-20261202-1220.md %})，本页只作入口
- **边界**：
  - `PASS_QC_RECORD_ONLY` 只是记录门禁，不设动力学及格线。
  - `T200` / `forceReq_N` 保持 license-pending。
  - 不回写 Prefab。
  - 差动 `B4` 暂缓。
  - 可选倒车 `B3` 补采已执行并收尾（记录门禁通过，主口径 `n_clean_coast = 0`，不纳入正式干净衰减样本）。
  - 不混入 Target A 或 GNSS 脱敏等未合并事项。
  - 未在官方 `ExampleScene` 或实艇上核验

#### Stage-1C A-Hold · A3-R8-S6 三轮对照（R1/R2/R3）
{: .no_toc #detail-ver-s6 }

- **证据摘要**：
  - **2026-12-07**：同一 S6 配置（`pre_enable_only` / `cb_trace` / `cb_group_mode=default`）独立三轮。
  - **R1**：`hold_end` 窗长 5.013 s、窗内 max `recv_gap` 0.1699 未 trip、thr0.05 为 23/23 not_blocked；
  - **R2**： `FAIL_STOP`/`hold_aborted` 窗长 3.991 s、窗内 0.2126 trip、14/14 not_blocked；
  - **R3**： `hold_end` 窗长 5.007 s、窗内 0.1307 未 trip、18/18 not_blocked；
  - **三轮**： `recv_ts` 相邻间隙 max ≈0.0503–0.0504 s（无 >0.10）。
  - 完整表与预登记口径见 [Stage-1C A-Hold · A3-R8-S6 三轮对照]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %})，本页只作入口
- **边界**：
  - 验证摘要草稿，**不是**动力学 PASS / 修复 / 根因。
  - `RESULT_OK=True` 不是 PASS。
  - 门禁未放宽。
  - `T200` / `forceReq_N` 许可未决。
  - 采样开销未验证，不得当根因。
  - 只允许写「H7 作主因持续被削弱；N=3，仍弱」与「越线像门限附近自然波动」

#### 开源许可证审计
{: .no_toc #detail-ver-license }

- **证据摘要**：
  - **2026-11-29**：只读盘点（`ERRCOUNT=0`，`WARNCOUNT=1`，Editor 未打开）核对了锁定提交、根 LICENSE 哈希与包内声明，并完成三类分类。
  - **已明确**：官方模块根 LICENSE 多为同一份 Apache-2.0（须保留许可证与版权声明），`uuv_sensor_msgs` 为 BSD 3-Clause。
  - **仍有缺口**：`marus2-proto`、部分资产与嵌入文件仍有缺口；Unity / HDRP 受引擎许可约束。
  - 详见 [§开源许可证审计](#开源许可证审计)
- **边界**：
  - 只读盘点与分类，**不是**许可证已通过，也**不是**可无条件再分发。
  - 不得把全部仓库与资产写成同一许可证已验收。
  - 工作区差异只作边界记录。
  - 粉色地形、Vulkan 水体警告与 `RNG_CS.compute` 缺 kernel 不归因于许可证

- **其后裁定**：2026-12-09 用户选定方案 C「分项裁定 + 内部使用」【用户确认】。详见 [§许可证裁定（2026-12-09）](#license-decision-20261209)

---

## 推进力单位换算

{% include formula.html %}

---

## 历史验证数值

来源：用户回传的调试输出（转述）。制作本页早期版本时未直接读取原始备份文件。

| 符号 | 含义 | 记录值 | 来源性质 |
| --- | --- | --- | --- |
| *u* | 推进指令输入 | `0.12` | 历史调试记录 |
| *C*(*u*)，即 `curveOut` | 曲线输出 | `0.200008854` kgf | 历史调试记录 |
| *F*<sub>N</sub>，即 `forceN` | 换算后的力 | `1.96141684` N | 历史调试记录 |

用上面的定义做一致性核对（这是算术说明，不是新的测量）：

```
9.80665 × 0.200008854 = 1.961416828（截断）  ≈  1.96141684 N
```

与记录给出的 `1.96141684` N 在该记录位数上一致。同一条记录还写明：该力在同实例 `FixedUpdate` 的 `AddForceAtPosition` 调用位置被记录到，随后显式归零生效。

- 2026-11-25 测试场景 CSV 在同一输入 `0.12` 处打印的 `forceReq` 为 `1.961417` N，与历史求值 `ThrusterAsset` T200-V16 `Evaluate(0.12) * 9.80665 = 1.96141684` N 在六位小数上一致。
- 这是本机实测核对，不替换上表的历史调试来源，也不提供完整 *C*(*u*) 曲线。
- 同日稍后的离散短脉冲又在其他输入点做了同样的 6 位小数对照，见 [§推进与转向闭环核验](#推进与转向闭环核验)。

{: .warning-title }
> 精度与动力学界限
>
> 这些小数来自调试输出或步骤记录 CSV，不能当成已经过仪器标定的有效数字。历史记录证明「输入 → 求值 → 施力调用 → 归零」，**不能写成动力学已验证**。完整 *C*(*u*) 曲线仍未给出。艇体速度与位移的本机实测记录见下一节；该记录同样不评价动力学精度。

---

## 阶段 1 测试场景运动验收

整理日期：2026-11-25，时区 America/Los_Angeles（PST，UTC-8；文档统一对照 Asia/Shanghai，UTC+8 = PST+16h）。性质：**本机实测**，仅测试场景。CSV 文件名中的时间戳按本站既有约定视为 UTC。

本次记录到阶段 1 原先缺少的「施力之后的速度与位移」，并在同一次运行中记录到显式三零后的零力保持窗。这满足此前写下的短时验收标准：记录到与施力时刻对应的速度或位移，且不评价动力学精度。不必再重做同一脉冲。运动幅度不是显式归零补测的通过标准。

### 场景与输入条件

- 独立测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity` 由 `ExampleScene` 另存得到。原 `ExampleScene` 没有被覆盖保存；只在测试场景中关闭了 `marus_boat` 上的 `ASV Primitive Controller`，并且没有对 Prefab 执行 Apply。详见 [源码与状态限定]({% link docs/issues/code-status.md %}#测试场景与原场景边界)。
- 适配器为回环 `127.0.0.1:30052`。ROS 2 Jazzy。`ROS_DOMAIN_ID` 未设置。
- 输入路径：`std_msgs/msg/Float32MultiArray` 话题 `/marus_boat/pwm_out`。命令行发布 `0.12` 时，float32 可能打印为 `0.11999999731779099`，这是预期舍入。CLI 出现 `publishing #1` 还不等于已证明到达，需看 CSV。
- 四份 CSV 中的刚体实例标识均为 `568105589213755872`，推进器通道为 0=`568105589213755698`、1=`568105589213755692`、2=`568105589213755686`（与零输入路径及后续会话一致）。CSV 本身不能证明该刚体的 GameObject 名称是 `marus_boat`。

### 记录文件位置

- 步骤记录 CSV 写在 `Application.persistentDataPath/usv-records`。本机示例工程对应 `$HOME/.config/unity3d/LABUST/marus2-example/usv-records`。这是实测路径，不是新功能。`$HOME/usv-projects/logs` 不是该 CSV 目录，本机在该路径只见过适配器日志。原始 CSV 不作为本站公开附件
- 下表以文件名、字节数和 SHA256 标识。

### 必须分开的结论类型

| 类型 | 本项怎么用 |
| --- | --- |
| 本机实测 | 四份 CSV 中的输入、请求推力、施力窗、速度与位移记录 |
| 方案估计 | 无阻力计划对照速度约 `0.002615` m/s，只作对照，不设通过阈值 |
| 未验证（该次运动验收范围内） | 该次未覆盖 GPS 精度 / 频率 / 坐标系（同日稍后另做核验，见 [§GNSS / GPS 精度、发布频率与坐标系约定](#gnss-gps-约定核验)）；完整推进曲线；动力学精度；CSV 所对应的 GameObject 名称 |
| 官方 / 源码结论 | 历史单位换算 1 kgf = 9.80665 N；`force_after` 的 `phase` 为 `after_add_force_call_not_solve`，表示 `AddForce` 调用之后，不是解算之后 |

超时（约 0.20 秒仿真时间）会停止继续 `AddForce`，但不会清掉 `LastForceRequest`。停止发布者、停止适配器或退出 Play，都不是显式归零。

### 无指令基线

`usv_step_20261125_163045_736_89b1d07201b549919d86c0f30cc37842.csv`，97,738 字节，SHA256 `a77edb83403d73728fd60f6fde98d07bed5fad73f97abf580bb4fa0b0ec0041c`。

- 401 条记录，全部为 `motion_pre_solve`
- 步进 1–401，`fixedTime` 13.279990–21.279990 秒，共 8.000 秒仿真。最大位置偏移约 1×10<sup>−6</sup> m，最大速度约 6.32×10<sup>−6</sup> m/s。这是低漂移的无指令基线，不能当作施力响应验收。

### 三路零输入

`usv_step_20261125_180322_912_1440246f99734fd9a1a8e9297a81244c.csv`，280,631 字节，SHA256 `fd943426d8412f8f656bff22e2069bed2d387604c08f74b1080a7c154677f255`。

- **记录数**：1,150 条记录：1,078 条运动，以及 3 条输入、3 条请求、33 条施力前、33 条施力后。
- **相关标识**：`538035ea9383430ea147b31844f740f4` 出现在 16.899990 秒、第 539 步；三路输入与请求推力均为 0 N。
- **施力记录**：随后在 16.919990–17.119990 秒，每路连续 11 对零矢量施力记录。
- **运动时间**：6.139998–27.679990 秒，共 21.54 秒仿真。
- **速度**：零指令之后的最大速度约为 9×10<sup>−6</sup> m/s；此前出现过约 0.00149 m/s 的更大速度，不得算进这条零指令。

### 非零脉冲（本次未发显式三零）

`usv_step_20261125_182209_244_d816a5de82dc4038be6de132ecebb7c5.csv`，1,384,342 字节，SHA256 `ea6d3b19b1c4c860a4315aaa033e039361bc4982044c029795100371311c6fbc`。

- **记录数**：5,638 条记录：5,566 条运动，以及 3 条输入、3 条请求、33 条施力前、33 条施力后；没有第二组零输入。
- **输入**：在 18.979990 秒、第 847 步，相关标识 `5ee369fb71c243b187e81e02d4e65c1d`。
- **通道**：通道 0/1 输入为 0.120000，请求推力各为 1.961417 N；通道 2 为 0。
- **施力窗**：18.999990–19.199990 秒，每路 11 步。
- **纵向世界力**：约为 `(-0.000901, -0.089715, 1.959364)` N；艏侧通道为 0。
- **运动时间**：2.059999–113.360000 秒，共 111.30 秒仿真。

- **启动瞬态**：开头垂向启动瞬态约为 0.111 m/s，在脉冲前已经稳住。
- **脉冲前**：最后 5 秒速度不超过约 1.005×10<sup>−5</sup> m/s，位置约在 `(-0.001664, -0.168124, -10.022200)`。
- **前向速度峰值**：约为 0.002661 m/s，出现在 19.219990 秒；无阻力方案估计约为 0.002615 m/s，只作对照。
- **前向位移**：约 0.00407 m，最大约 0.00409 m。
- **其后**：约 10 至 15 秒内因阻尼衰减，不是显式归零。
- **边界**：用户较早退出 Play，本文件不能证明 `LastForceRequest` 已被清除。

### 同会话显式归零补测

`usv_step_20261125_183500_131_103ecd64a5364072a03267877e2b9af2.csv`，3,146,961 字节，SHA256 `8562c9648e20772e5aceccd1306a91408fdc63383d5618059e2188ed990147d0`。

12,763 条记录：12,619 条运动，以及 6 条输入、6 条请求、66 条施力前、66 条施力后。运动时间为 1.419999–253.779900 秒，共 252.36 秒仿真。

- 第一组相关标识 `db39216cfc5c4a11bb497318c3c750b7`，出现在 36.779990 秒、第 1769 步：通道 0/1 输入为 0.120000，请求推力各为 1.961417 N，通道 2 为 0。
- 施力窗为 36.799990–36.999990 秒，每路 11 步，世界力约为 `(-0.000891, -0.089715, 1.959364)` N。

第二组相关标识 `fbc4c74104264101b9980ef82ba22a49`，出现在 178.859900 秒、第 8873 步：三路输入与请求推力均为 0 N。随后新开零力窗 178.879900–179.079900 秒，每路 11 对记录，力矢量全部为 0。

两组相隔 142.079910 秒，是因为当时保持运行以等待下一段批准。非零施力窗在 36.999990 秒已经超时结束，所以后面这段新的 0.20 秒零力窗更能说明 `LastForceRequest` 已被显式清零，并且施力计时被重新打开，而不是第一段脉冲的残留。

- **幅度**：运动幅度只作对照，不是本项通过标准。
- **脉冲前**：最后 5 秒最大速度约为 2×10<sup>−6</sup> m/s。
- **前向速度峰值**：约为 0.002664 m/s，出现在 37.019990 秒。
- **前向位移**：最大约 0.00410 m。
- **显式三零**：发出显式三零时艇体已经重新稳住，清零后没有出现新的前向加速，这符合零力作用在已静止艇体上的预期。
- **垂向启动瞬态**：开头仍有垂向启动瞬态：首个采样 `vy = 0.112653` m/s，约 1.66 秒时速度峰值约 0.182 m/s，不得算进这次脉冲。

### 会话收尾

- 上述会话结束后已退出 Play 并关闭 Recording。
- 适配器（该次进程号 103897，监听 `127.0.0.1:30052`）随后用 Ctrl+C 停止，进程正常结束，`ss` 显示 30052 端口已无监听。
- 关闭过程中出现过 rosout「publisher's context is invalid」，按 ROS 2 拆除时的常见提示记录，不作为新的项目缺陷写入已知问题清单。

### 本项尚未覆盖

- GPS / GNSS 精度、发布频率与坐标系：该次运动验收未覆盖。同日稍后的核验结论见 [§GNSS / GPS 精度、发布频率与坐标系约定](#gnss-gps-约定核验)，不得把本节读成该项仍完全未经记录，也不得读成定位已验收
- 完整 *C*(*u*) 曲线，以及动力学精度或通过阈值。该次运动验收本身只覆盖对称前向 0.12；同日稍后另有多档前向、左右单侧、艏侧与对称倒车的离散短脉冲记录，见 [§推进与转向闭环核验](#推进与转向闭环核验)，那些记录同样不是完整曲线或动力学精度验收
- 用 CSV 单独证明 GameObject 名称
- 粉色地形与 Vulkan 缺少 `_WaterCameraHeightBuffer` / `_WaterLine` 仍为已知问题；本次 Play 中再次出现，不是新错误，也未自动消失
- 把超时停力、停止发布或退出 Play 写成显式归零

---

---

## GNSS / GPS 精度、发布频率与坐标系约定 {#gnss-gps-约定核验}

- **整理日期**：2026-11-25，时区 America/Los_Angeles（PST，UTC-8；文档统一对照 Asia/Shanghai，UTC+8 = PST+16h）。
- **本机实测**：约在当天 11:50–12:12（PT）。
- **工程机本地日志**：终端与 Unity Console 的本地日志时间约为 2026-11-26 03:50–04:06，推断为 UTC+8，与 PT 相差 16 小时，互相一致。
- **性质**：**本机实测**，仅测试场景。不发推力，不保存场景。

本次记录到已发布完成标准所允许的结论路径：发布频率与坐标系约定有可核对的记录，数值正确性按当时条件无法核验。这满足「记录到可核对的精度、发布频率或坐标系约定结论；或明确记下当时无法核验的条件」。**不得**把话题有消息写成定位已验收，也**不得**写成 GPS 精度已通过。

### 测了什么、没测什么

先分清三种时间基准。不要把它们混成同一个「频率」。

| 时间基准 | 本次怎么用 | 本次结果 |
| --- | --- | --- |
| 设定值 | Inspector 配置项（详单见下） | 均为 100（仅配置，非实测频率） |
| 消息头时间戳间隔 | `header.stamp` 相邻间隔（非墙钟） | 80 条均值约 0.0400 s（约 25.000 Hz） |
| 墙钟接收频率 | 订阅端墙钟速率（如 `ros2 topic hz`） | 无正式统计；Python 抽样 `3.520 s`（详单见下） |

**GNSS 时间基准表详单**
{: .no_toc }

- **设定值**：Inspector 里的 `SampleFrequency` / `GnssGrpc.UpdateFrequency` 均为 100；这只是配置，**不是**已测到的话题频率；`TfStreamerGrpc.UpdateFrequency` 为 1，那是 TF，不是 NavSatFix 频率。
- **消息头时间戳间隔**：用 `/marus_boat/gps` 的 `header.stamp` 计算相邻间隔；该时间戳来自 `TimeHandler.TimeDouble`，**不是**墙钟，也不要把它换算成本次试验的日历时间；80 条样本的平均间隔约 0.0400 s，对应约 25.000 Hz，与设定 100 Hz 不一致。
- **墙钟接收频率**：订阅端按计算机墙钟统计的接收速率，例如 `ros2 topic hz --wall-time`（官方说明也写了：这可能受机器和 QoS 影响，不必等于发布端设定）；本次因 `ros2 topic hz` 不接受 `--no-daemon` 报错而即停，未重试，也未另批补测，故**没有**正式 `hz` 统计；Python 抽样的 `elapsed_wall_s=3.520` 只是附带观察（含发现延迟），与 25 Hz 同量级、不像 100 Hz，但不是 `ros2 topic hz` 结果。

- 本次还核过：话题是否仍能收到完整 `NavSatFix`
- `header.frame_id` 与组件 Frame Id 是否一致
- 当时实际原点
- 静止样本是否与 Inspector 的 Point 一致到很高位。本次**没有**做位移方向检查，**没有**独立真值，**没有**把纬度差换算成米作为结论，也**没有**拆开验证频率差异发生在采样、发送还是适配器。

### 场景与连接条件

- 独立测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`。原 `ExampleScene` 没有被覆盖保存；`ASV Primitive Controller` 仍关闭；没有对 Prefab 执行 Apply。退出 Play 时不保存。详见 [源码与状态限定]({% link docs/issues/code-status.md %}#测试场景与原场景边界)。
- 适配器为已发布启动方式：回环 `127.0.0.1:30052`。日志出现 `gRPC ROS adapter server running on 127.0.0.1:30052`。ROS 2 Jazzy。`ROS_DOMAIN_ID` 未设置。官方示例 README 里曾经出现过默认端口 50051，**不是**本次使用的端口。
- 第 0 段只读核对该次锁定提交，与已发布锁定一致：example `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06`；core `747bcee11adfa0f4bbd60db698b24794ab5581c8`；sensors `c88714d750d0b0d99dcfde77694ec5f37d407ec5`；sensors-grpc `485146512c8011a1586570d635e8f240ee43f667`；proto `807af27a08b242748232c6ef87f0d68a675d2040`；adapter `7af7a0b492bb8c55948a2c839a9f077b7cfe4173`。
- 场景里没有 `GeoOrigin`。`ros2 param list --no-daemon --spin-time 2` 按 origin / latitude / longitude / d2 / LocalOrigin 过滤后为 `matched_lines=0`。因此没有在运行时发现 `/d2/LocalOriginLat` 或 `/d2/LocalOriginLon` 被实际写入。
- Prefab 中 `gps` 物体的本地坐标为 `{x: 0, y: 1.35, z: 0.65}`（第 0 段本机 YAML 只读核对）。
- 粉色地形仍存在。Console 可见原有 Vulkan 水体警告（缺少 `_WaterCameraHeightBuffer` / `_WaterLine`），错误计数为 0。这些只记「仍存在」，不作为本包失败条件，也不在本包修理。

第 2 段 Play 运行时，Inspector 手抄值如下（只看，未改）。插图均为当时截图原件，不是生成图。

![Play 运行时 GnssSensor Inspector]({{ '/assets/images/gnss-20261125/01-gnss-sensor-inspector.png' | relative_url }})

- `GnssSensor` 启用：Frame Id `marus_boat/gps_frame`，Sample Frequency 100，NoiseType `NoNoise`，isRTK 勾选，Maximum Operating Depth 0.5
- Point 纬度为 `44.9999162186072`、经度为 `15.000000067459403`、高度为 `1.1507192966571342`
- Origin 纬度为 45、经度为 15、高度为 0。

![Play 运行时 GnssGrpc Inspector]({{ '/assets/images/gnss-20261125/02-gnss-grpc-inspector.png' | relative_url }})

`GnssGrpc` 启用：Update Frequency 100，Address `marus_boat/gps`，Message Queue Size 10000。

![Play 运行时 TfStreamerGrpc Inspector]({{ '/assets/images/gnss-20261125/03-tf-streamer-grpc-inspector.png' | relative_url }})

`TfStreamerGrpc` 启用：Update Frequency 1（这不是 NavSatFix 频率），Parent `marus_boat`，Parent Frame Id `marus_boat/base_link`，Frame Id `marus_boat/gps_frame`。

![Play 运行时 RosConnection Inspector]({{ '/assets/images/gnss-20261125/04-rosconnection-inspector.png' | relative_url }})

- **`RosConnection`**：
  - serverIP `localhost`，serverPort 30052；
  - Realtime Simulation 开；
  - Origin Frame Name `map`；
  - OriginFrameLatitude `/d2/LocalOriginLat`，OriginFrameLongitude `/d2/LocalOriginLon`；
  - DefaultLatitude 45，DefaultLongitude 15。
- **Console**：记有 `[04:00:51] Connected to the ROS Server` 与 `[04:06:32] Shut down of grpc channel successful`（工程机本地时钟，推断为 UTC+8）。

![测试场景 Play 中的编辑器与 Console]({{ '/assets/images/gnss-20261125/05-editor-console-scene.png' | relative_url }})

### 必须分开的结论类型

| 类型 | 本项怎么用 |
| --- | --- |
| 本机实测 | 话题抽查、字段原数、Inspector 手抄、`header.stamp` 统计、端口释放 |
| 官方资料 | ROS 2 枚举定义、原点改写规则、`Unity2Map` 与协方差源码定义（详单见下） |
| 附带观察 | Python 抽样 `elapsed_wall_s=3.520`，非 `ros2 topic hz` 结果 |
| 未验证 / 未做 | 数值正确性、正式 `hz` 统计、频差原因、位移方向检查（详单见下） |

**证据类型表详单**
{: .no_toc }

- **本机实测**：话题抽查、消息字段原数、Inspector 手抄值、`header.stamp` 间隔统计、参数列表过滤结果、收尾时端口已释放。
- **官方资料**：ROS 2 Jazzy 对 `NavSatStatus` / `position_covariance_type` 的枚举含义；无 `GeoOrigin` 时原点来自 `RosConnection` 默认纬度 / 经度，连接后可被 `/d2/LocalOriginLat`、`/d2/LocalOriginLon` 改写；`Unity2Map` 为 Unity `(x, y, z)` → ENU `(x, z, y)`；`GnssGrpc` 与适配器都未赋值协方差；这些是源码或消息定义，不是本次用位移证明了公式。
- **未验证 / 未做**：数值正确性（无独立真值）；墙钟接收频率的正式 `hz` 统计；频率差异原因；位移方向检查；把纬度差换算成米。

### 第 1 段：完整消息抽查

- 话题列表中有 `/marus_boat/gps`。
- `ros2 topic info` 显示类型为 `sensor_msgs/msg/NavSatFix`，发布者为 1，订阅者为 0。
- 抽到的一条完整消息如下。
- 完整消息指能看到 `header`（含 `stamp` 和 `frame_id`）、`status`、`latitude`、`longitude`、`altitude` 以及协方差相关字段。
- 协方差即使是全 0，也不算消息不完整。

| 字段 | 记录值 |
| --- | --- |
| `header.stamp` | `sec: 1795636358`，`nanosec: 42793751`（`TimeHandler.TimeDouble`，不是墙钟） |
| `header.frame_id` | `marus_boat/gps_frame` |
| `status.status` | 2 |
| `status.service` | 1 |
| `latitude` | `44.99991621787778` |
| `longitude` | `15.000000067510223` |
| `altitude` | `1.150719296657085` |
| `position_covariance` | 9 个 0.0 |
| `position_covariance_type` | 0 |

适配器日志目录为 `$HOME/.ros/log/2026-11-26-03-50-46-300422-$HOST-113066`。这一段只证明当时仍能收到完整消息，不能单独结束本包，也不能写成定位已验收。

### 第 2 段：发布频率

设定值见上文 Inspector：采样与 GNSS 发送均为 100。消息头时间戳抽样使用 sensor_data QoS，目标 80 条，超时 8 s，实际 `collected=80`，`elapsed_wall_s=3.520`。结果按原数抄录：

| 项 | 记录值 |
| --- | --- |
| `stamp_first` | `1795637079.2901325` |
| `stamp_last` | `1795637082.4501314` |
| `stamp_span_s` | `3.159998893737793` |
| `dt_count` | 79 |
| `dt_mean_s` | `0.03999998599668093` |
| `dt_min_s` | `0.039999961853027344` |
| `dt_max_s` | `0.040000200271606445` |
| `dt_std_s` | `7.192620921927455e-08` |
| `freq_from_stamp_mean_hz` | `25.000008752077484` |

间隔非常稳定，均值约 0.0400 s，对应约 25.000 Hz，与设定的 100 Hz **不一致**。差异卡在采样、发送还是适配器，本次没有拆开验证。不要另设通过或失败阈值，也不要把 Prefab 或 Inspector 上的 100 写成已经测到的话题频率。

同一次抽样的第一条消息为：

- `frame_id`：`marus_boat/gps_frame`
- `status`：2；`service`：1
- 纬度：`44.9999162186072`；经度：`15.000000067453241`；高度：`1.1507191775872645`
- 协方差全为 0；`position_covariance_type` 为 0。

- 墙钟命令 `timeout -s INT 15 ros2 topic hz /marus_boat/gps --window 200 --wall-time --no-daemon --spin-time 2` 失败，报错为 `ros2: error: unrecognized arguments: --no-daemon`。
- 已按报错即停，未重试。
- 因此墙钟接收频率本次没有正式 `hz` 统计。

### 第 2 段：坐标系约定

第 2 段开始时抽到的一条静止样本为：

- `frame_id`：`marus_boat/gps_frame`
- `status`：2；`service`：1
- 纬度：`44.9999162186072`；经度：`15.000000067454103`；高度：`1.150718821082211`
- 协方差全为 0；`position_covariance_type` 为 0。

- `header.frame_id` 为 `marus_boat/gps_frame`，与 `GnssSensor` 和 TF 组件的 Frame Id 一致。
- **当时原点**：按纬度 45、经度 15、高度 0 记录。依据是：
  - 场景中没有 `GeoOrigin`；
  - 参数列表未发现可改写原点的匹配项；
  - Inspector 中 Origin 仍为 45 / 15 / 0，与 `RosConnection` 的 DefaultLatitude / DefaultLongitude 一致。
  - 官方源码还写了：连接成功后可以尝试用 `/d2/LocalOriginLat`、`/d2/LocalOriginLon` 改写原点；本次运行没有发现这些参数，所以把 45 / 15 / 0 记为当时实际原点，而不是把默认值写成不可被改写的永久事实。
- 静止样本与 Inspector 的 Point（纬度 `44.9999162186072`、经度 `15.000000067459403`、高度 `1.1507192966571342`）一致到很高位：纬度在第 2 段 echo 与 Python 首条消息中完全相同；经度、高度在最后几位有微小差别。这只说明话题和同一套 `Unity2Geo` 换算链一致，**不是**独立精度。
- 该样本接近原点但并不重合：纬度约小 \(8.378\times 10^{-5}\) 度，经度几乎重合，高度约 1.151 m。这符合传感器挂在 `gps` 子物体上、而不是场景原点这一设定。本次没有另批位移试验，也没有把纬度差换算成米作为结论。
- 官方源码中的 `Unity2Map`（Unity `(x, y, z)` → ENU `(x, z, y)`）只作为约定记录。位移方向检查未批准、未做，因此不能写成这次已经用运动证明了轴向。

### 第 2 段：数值正确性

**无法核验。** 这是已发布完成标准允许的合格路径，不是把精度写成已经通过。

当时条件如下：

- 没有独立于这套换算链的第二数据源或外部真值。
- 噪声类型为 `NoNoise`，不能当作已经过噪声模型标定。
- 协方差全为 0，`position_covariance_type` 为 0。按 ROS 2 Jazzy 的 `NavSatFix` 定义，0 表示 `COVARIANCE_TYPE_UNKNOWN`。官方源码上 `GnssGrpc` 与适配器都未赋值协方差，与本次观测一致。不要把全 0 协方差写成已给出的精度指标。
- `isRTK` 已勾选。消息 `status` 为 2、`service` 为 1。按 ROS 2 Jazzy 的 `NavSatStatus` 定义，2 为 `STATUS_GBAS_FIX`，1 为 `SERVICE_GPS`。这只是枚举对应，不能当精度证据。

- 枚举定义见：[NavSatFix.msg](https://github.com/ros2/common_interfaces/blob/jazzy/sensor_msgs/msg/NavSatFix.msg)、[NavSatStatus.msg](https://github.com/ros2/common_interfaces/blob/jazzy/sensor_msgs/msg/NavSatStatus.msg)。
- 引用这些定义只说明字段本身的含义，不表示本项目已经按该定义提供了可核验的精度。

### 三项结论汇总

| 项 | 结论 | 不得写成 |
| --- | --- | --- |
| 发布频率 | 设定 100 Hz；消息头时间戳间隔稳定约 0.0400 s，对应约 25.000 Hz，与设定不一致。差异原因未拆开验证。墙钟 `hz` 未测到 | 已按 100 Hz 发布；频率已验收通过或失败（本次未设阈值） |
| 坐标系约定 | `frame_id` 与组件一致；当时原点按 45 / 15 / 0 记录；静止样本与 Inspector Point 一致到很高位（链路一致性）；样本接近原点但不重合，符合传感器在 `gps` 子物体上。未做位移试验 | 地球换算公式已由本次位移证明；独立定位精度已核过 |
| 数值正确性 | 无法核验。条件见上一小节 | 定位已验收；GPS 精度已通过；`isRTK` / GBAS_FIX / 协方差证明了精度 |

### 会话收尾

- 上述会话结束后已退出 Play，弹出保存则选择不保存。
- 适配器随后用 Ctrl+C 停止，进程正常结束，`ss -ltnp 'sport = :30052'` 仅有表头、无监听。
- 关闭过程中出现过 rosout「publisher's context is invalid」，与既知记录一致，按 ROS 2 拆除时的常见提示记录，不作为新的项目缺陷写入已知问题清单。

### 本项尚未覆盖

- 墙钟接收频率的正式 `hz` 统计；补测须另批，本稿不授权自动重试
- 把发布频率差异拆开到采样、发送或适配器
- 位移方向检查，以及用独立真值核验数值正确性
- 完整 *C*(*u*) 曲线，以及动力学精度（本包范围之外；同日稍后的离散短脉冲见 [§推进与转向闭环核验](#推进与转向闭环核验)，仍不是完整曲线验收，阶段 1 仍为进行中）
- 粉色地形与 Vulkan 缺少 `_WaterCameraHeightBuffer` / `_WaterLine` 仍为已知问题；本次 Play 中再次出现，不是新错误，也未自动消失，不在本包修理

## 推进与转向闭环核验（离散短脉冲） {#推进与转向闭环核验}

- **整理日期**：2026-11-25，时区 America/Los_Angeles（PST，UTC-8；文档统一对照 Asia/Shanghai，UTC+8 = PST+16h）。
- **本机实测**：约在当天 23:19–23:47（PT）。
- **工程机本地日志**：终端与 Unity Console 的本地日志时间为 2026-11-26 15:19–15:47 CST（UTC+8），与 PT 相差 16 小时，互相一致。
- **性质**：**本机实测**，仅测试场景。
- **操作**：三次 Play 都走 ROS 话题 `/marus_boat/pwm_out`，每次脉冲后都发了显式三零。

- 本次记录的是离散短脉冲（约 0.20 s 施力窗）在若干输入点上的请求推力、施力位置、速度、位移与偏航，并把这些请求推力与官方 `T200-V16` 关键点的非加权三次 Hermite 对照。
- 这**不是**完整 *C*(*u*) 曲线验收，也**不是**动力学精度验收，不设达标或失败阈值。
- 阶段 1 仍为进行中。
- 本节不授权自动追加新脉冲。

### 场景与输入条件

- 复用已另存的测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`。三次会话均未覆盖保存原 `ExampleScene`，未对 Prefab 执行 Apply，`ASV Primitive Controller` 保持关闭，也没有与 WASD 混用。
- 适配器为回环 `127.0.0.1:30052`。ROS 2 Jazzy。`ROS_DOMAIN_ID` 未设置。
- 输入路径：`std_msgs/msg/Float32MultiArray` 话题 `/marus_boat/pwm_out`。命令行把 `0.24` 打成 `0.23999999463558197`、把 `-0.12` 打成 `-0.11999999731779099`，这是 float32 的预期舍入；CSV 打印为 `0.240000` / `-0.120000`。CLI 出现 `publishing #1` 还不等于已证明到达，需看 CSV。
- 三份新 CSV 中的刚体实例标识均为 `568105589213755872`，推进器通道为 0=`568105589213755698`、1=`568105589213755692`、2=`568105589213755686`，与 2026-11-25 运动验收会话一致。施力点再次印证通道绑定：0=左（port，约 x=−0.60 m），1=右（starboard，约 x=+0.60 m），2=艏侧（bow，约比质心靠前 2.1 m）。CSV 本身不能证明该刚体的 GameObject 名称是 `marus_boat`。

### 记录文件

步骤记录 CSV 仍写在 `$HOME/.config/unity3d/LABUST/marus2-example/usv-records`。原始 CSV 不作为本站公开附件；下表以文件名、字节数和 SHA256 标识。文件名中的时间戳按本站既有约定视为 UTC。

| 段 | 字节数 | 墙钟（PT） | 数据行 / 运动行 | `fixedTime_s` | 文件与 SHA256 |
| --- | ---: | --- | --- | --- | --- |
| 第 1 段对称前向 | 1,213,293 | 2026-11-25 23:19:11–23:19:38 | 4,962 / 4,386 | 9.039997–96.739970 s | 见下方详单 |
| 第 2 段左右单侧 | 614,459 | 2026-11-25 23:33:49–23:34:04 | 2,519 / 2,231 | 1.859999–46.459980 s | 见下方详单 |
| 第 2b 段艏侧与倒车 | 481,106 | 2026-11-25 23:46:23–23:46:38 | 1,972 / 1,684 | 1.699999–35.359990 s | 见下方详单 |


**推进短脉冲 CSV 表详单**
{: .no_toc }

- **第 1 段对称前向**
  - 文件：`usv_step_20261126_071841_307_58a901f19967470e99b7233ba902eab0.csv`
  - SHA256：`a7fdcc15c86ceb666b539aa5d3e03df90c4501a9a9e54d3c26e1ca87e88383a8`
  - 时间：2026-11-25 23:19:11–23:19:38。
- **第 2 段左右单侧**
  - 文件：`usv_step_20261126_073340_798_ae9babb5010942949b74fe426cddf36c.csv`
  - SHA256：`22b9adb801a4000c49f8059fb6f244f30562f1d033337d148024e3fd339f4fe0`
  - 时间：2026-11-25 23:33:49–23:34:04。
- **第 2b 段艏侧与倒车**
  - 文件：`usv_step_20261126_074613_473_20f7c0cfe2394d1baf1c4e319a5c9ff7.csv`
  - SHA256：`93fa0f98bc18cbb345fe0222d060a0a7e8f6f2878024ff7dcdb06b4cff9f3958`
  - 时间：2026-11-25 23:46:23–23:46:38。

- 三份文件的 33 列表头均与记录器 1153 的 `UsvStepLog.Header` 一致。每次指令都是 3 条 `input` + 3 条 `force_request` + 每路 11 步 `force_before` / `force_after`
- 显式三零都把三路 `forceReq_N` 清为 0 N，并新开 0.20 s、每路 11 步的零矢量施力窗。超时停力不等于显式清零。

### 与官方 T200-V16 离散点对照

对照方法：用官方 `T200-V16` 关键点的时间、推力（kgf）与斜率，做非加权三次 Hermite，再乘 \(g=9.80665\) 得到牛顿。这**不是**本机对 Unity `AnimationCurve.Evaluate` 的现场调用。CSV 的 `forceReq_N` 按打印的 6 位小数比较。

| 输入 *u* | 实测单路 `forceReq_N` | 非加权 Hermite × 9.80665 | 说明 |
| --- | ---: | ---: | --- |
| +0.12 | +1.961417 N（第 1 段，通道 0=1） | +1.9614170254 N | 与同日运动验收及历史调试记录在 6 位小数上一致 |
| +0.18 | +6.374398 N（第 1 段，通道 0=1） | 一致到 6 位小数 | 双侧对称前向 |
| +0.24 | +11.768060 N（第 1、2、2b 段；第 2b 为通道 2） | +11.7680604129 N | 左、右、艏三路在该点的单路请求推力相同 |
| +0.36 | +26.968430 N（第 1 段，通道 0=1） | +26.968426 N | 相差 0.000004 N，只作记录，不另编阈值 |
| −0.12 | −2.451649 N（第 2b 段，通道 0=1） | −2.4516492639 N | 一致到 6 位小数 |

- **非奇对称**：官方 T200-V16 **并不是**绕 *u*=0 奇对称：靠近 +0.12 的关键点是 +0.2 kgf，靠近 −0.12 的是 −0.25 kgf。
- **因此**：`|-0.12|` 的请求推力绝对值比 `+0.12` 大约 0.490232 N。
- **边界**：这是曲线既有形状，不是记录器算错，也不写成缺陷或已修复项。
- **关键点乘积**：资产里最接近 −0.12 的关键点乘 \(g\) 得 −2.4516625 N（有时写成 −2.45166 N），那是关键点本身的乘积，不是恰好在 *u*=−0.12 处的插值。

### 第 1 段：对称前向 0.12 / 0.18 / 0.24 / 0.36

四档双侧对称前向，各跟一次显式三零，全部写入同一份 CSV。每档施力窗均为 11 步、0.200000 s；通道 2 保持 0。位移取该档脉冲前已稳住的状态到下一档（末档到会话结束）的 `posZ` 增量，以便对照运动过程中的滑行，不是只算到三零瞬间。

| 输入 | 单路 `forceReq_N` | 峰值 velZ | 至下一档或结束的 Δz |
| --- | ---: | ---: | ---: |
| 0.12 / 0.12 / 0 | 1.961417 N | 0.002664 m/s | 0.409 cm |
| 0.18 / 0.18 / 0 | 6.374398 N | 0.008656 m/s | 1.342 cm |
| 0.24 / 0.24 / 0 | 11.768060 N | 0.015998 m/s | 2.479 cm |
| 0.36 / 0.36 / 0 | 26.968430 N | 0.036615 m/s | 5.668 cm |

- **净位移**：从第一档脉冲前到会话结束，前向净位移约 +0.098977 m（+9.90 cm），横向约 −0.10 mm，垂向约 +0.02 mm，航向变化约 0.0017°。
- **趋势**：峰值速度与位移随输入严格递增。
- **0.12 档**：与同日运动验收锚点（峰值 velZ 约 0.002664 m/s、前向位移约 0.00410 m）一致。
- **锁死排查**：脉冲前约 30 s 的 `posZ` 保持不变，说明不是刚体被锁死；幅度以厘米计，在拉远的 Scene 视图里容易看起来像没动。
- **边界**：本项仍**不评价动力学精度**。

![第 1 段对称前向的请求推力与前向速度、位移]({{ '/assets/images/propulsion-20261125/stage1_propulsion_curves.png' | relative_url }})

### 第 2 段：左右单侧差速

航向由四元数离线计算。Unity 左手系中，把艇体局部前向 `(0, 0, 1)` 旋到世界系：

```
fwd_x = 2 * (rotX * rotZ + rotW * rotY)
fwd_z = 1 - 2 * (rotX² + rotY²)
yaw = atan2(fwd_x, fwd_z)
```

`yaw > 0` 表示前向转向世界 +X（右舷）；从上往下看，这是绕 +Y 的顺时针旋转，也就是右转。`angVelY > 0` 使 yaw 增大。下面两组实测与此约定一致；`angVelY` 的时间积分与 Δyaw 分别只相差约 0.000053° 与 0.000003°。

| 输入 | 活动通道与 `forceReq_N` | 峰值 angVelY | 至三零 Δyaw | 峰值 velZ | 至三零 Δz / Δx |
| --- | --- | --- | --- | ---: | --- |
| `[0.24, 0, 0]`（左 / port） | 通道 0：11.768060 N | +0.005778 rad/s（+0.331055 deg/s） | +0.117031°（右转） | 0.007980 m/s | +1.198 cm / −0.206 cm |
| `[0, 0.24, 0]`（右 / starboard） | 通道 1：11.768060 N | −0.005769 rad/s（−0.330539 deg/s） | −0.116800°（左转） | 0.007994 m/s | +1.203 cm / +0.205 cm |

- 左右符号相反，幅值相对差约 0.16%–0.39%。
- 单侧 0.24 的峰值前向速度约为第 1 段双侧对称 0.24（0.015998 m/s）的一半，只作量级对照。
- 横摇 / 纵摇角速度与垂向速度在脉冲窗内仍为小量，没有异常大幅摆动。
- 两次相反偏航在会话结束时基本抵消（净 Δyaw 约 +0.000229°），净前向位移约 +2.48 cm。

必须如实记下：`velX` 的时间积分接近 0，解释不了约 ±2.05 mm 的 `posX` 变化。横向位移以 `posX` 为准记录，不能据此写成已经核清的侧漂动力学。单档偏航约 0.12°，在拉远的 Scene 视图里几乎看不出来。本次不评价「这个偏航够不够大」。

![第 2 段左右单侧的请求推力、偏航角速度、航向与俯视轨迹]({{ '/assets/images/propulsion-20261125/stage2_steering_yaw_curves.png' | relative_url }})

### 第 2b 段：艏侧与对称倒车

| 输入 | 活动通道与 `forceReq_N` | 主要运动 | 至三零的位移与航向 |
| --- | --- | --- | --- |
| `[0, 0, 0.24]`（艏侧） | 通道 2：11.768060 N（沿 +X，详单见下） | 峰 angVelY +0.010663 rad/s；velX +0.007748 m/s | Δyaw **+0.213089°**（右转）；Δx +0.487 cm |
| `[−0.12, −0.12, 0]`（倒车） | 通道 0/1 各 −2.451649 N，合 −4.903298 N | 峰 velZ **−0.003318 m/s**；角速近零 | Δz **−0.491 cm**（后退）；Δyaw −0.000115° |

**艏侧与对称倒车表详单**
{: .no_toc }

- **`[0, 0, 0.24]`（艏侧 / bow）**：通道 2 请求推力 11.768060 N，首步世界系力约为 `(11.767890, -0.063727, 0.002299)` N（主要沿 +X）；峰值 angVelY +0.010663 rad/s（+0.610945 deg/s），峰值 velX +0.007748 m/s，velZ 几乎为 0；至三零 Δyaw **+0.213089°**（右转，俯视顺时针）、Δx +0.487 cm、Δz −0.08 mm。
- **`[−0.12, −0.12, 0]`（对称倒车）**：通道 0 与 1 各 −2.451649 N，合计 −4.903298 N，首步世界系力约为 `(-0.008019, 0.112138, -2.449070)` N（主要沿 −Z）；峰值 velZ **−0.003318 m/s**，`|angVelY|` 最大约 0.000003 rad/s；至三零 Δz **−0.491 cm**（后退）、Δx −0.01 mm、Δyaw −0.000115°（航向几乎不漂）。

- 艏侧把艏推向右舷，产生右转，与第 2 段的符号约定相符
- `angVelY` 积分与 Δyaw 相差约 0.000045°。`velZ` 积分与倒车 Δz 相符（残差约 0.008 mm）。但艏侧的 `velX` 积分约为 +0.008617 m，与 Δx=+0.004870 m 相差约 3.75 mm。横向位移仍以 `posX` 为准记录，这一项与第 2 段属于同一类未解释清楚的现象，不掩饰，也不外推。

与第 1 段对称正向 +0.12（峰值 velZ 约 +0.002664 m/s，前进约 0.410 cm）相比，本次 −0.12 的请求推力绝对值更大，后退速度与位移幅值也略大。这与曲线在 ±0.12 的不对称相一致，不要外推成已经核清的正反向水动力对称性。

从第一档脉冲前到会话结束，净效果大约是艏侧带来的横向位移与右转，加上倒车带来的后退：Δx=+0.495 cm，Δz=−0.513 cm，Δyaw=+0.213°。三次会话的启动垂向瞬态（约 0.14–0.16 m/s）都出现在进入 Play 后的前几秒，不属于这些脉冲，也不算进响应。

![第 2b 段艏侧横向推力与对称倒车的请求推力、速度、航向与俯视轨迹]({{ '/assets/images/propulsion-20261125/stage2b_bow_reverse_curves.png' | relative_url }})

### 本项尚未覆盖

- 完整 *C*(*u*) 曲线，以及动力学精度或通过阈值。本节只核对了若干离散短脉冲。其后另有对称持续施力的描述性对照，见 [§对称持续施力对照](#对称持续施力对照)，同样不是完整曲线或动力学精度验收，阶段 1 **不标成整体关闭**
- 对称差速 `[0.12, −0.12, 0]`：本次未做
- 用 `velX` 解释横向 `posX` 变化的机制
- 用 CSV 单独证明 GameObject 名称
- 把超时停力、停止发布或退出 Play 写成显式归零
- 粉色地形与 Vulkan 缺少 `_WaterCameraHeightBuffer` / `_WaterLine` 仍为已知问题；三次 Play 中均再次出现（Console 错误计数为 0，警告 4 条），不是新错误，也未自动消失，不在本包修理
- 墙钟接收频率等 GNSS 未补测项；本节不授权那些补测

---

## IMU / LiDAR 与 TF 树核验 {#imu-lidar-tf-树核验}

- **整理日期**：2026-11-26 至 2026-11-27，时区 America/Los_Angeles（PST，UTC-8；文档统一对照 Asia/Shanghai，UTC+8 = PST+16h）。
- **性质**：本机实测，仅测试场景。
- **操作**：第 1、2 段与方案 A 均无推力、不开 Recording、不写新文件；方案 A 退出 Play 时不保存场景，也不对官方 Prefab 执行 Apply。
- **附件**：原始终端全文不作为本站公开附件。
- **本节范围**：只记录已测到的话题类型、发布关系、消息头时间戳间隔、关键字段摘要与 `/tf` 实际边集，以及源码 / Prefab 只读核对和一次临时根 TF 验证。

不得据此写成 IMU 或 LiDAR 已标定、精度已通过、噪声模型已验收，或官方 Prefab / 已保存测试场景已持久挂载 `map -> marus_boat/base_link`。不得把 Inspector 或脚本里的设定频率直接写成已经测到的话题频率。阶段 1 总体仍保持进行中。

### 测了什么、没测什么

本轮只做了四件事：

1. 第 0 段只读锁定核验：对照已锁定的六个仓库提交与指定文件 SHA256，确认测试场景仍只额外关闭 `ASVPrimitiveController`，且当时 `30052` 空闲。
2. 第 1 段短时连通与消息结构抽查（3.52 s）：确认 `/marus_boat/imu`、`/marus_boat/lidar`、`/tf`、`/tf_static` 的类型、发布 / 订阅关系与首帧结构。
3. 第 2 段 12.01 s 静止只读采样：统计 IMU、LiDAR 与 `/tf` 的消息头时间戳间隔、墙钟间隔，以及静止样本的字段范围；全程无推力。
4. 方案 A 临时根 TF 验证（6.02 s）：仅在测试场景的 `marus_boat` 根实例临时挂载 `TfStreamerGrpc`，确认可以补出 `map -> marus_boat/base_link`，且 `tf2_ros` 能把该边与既有传感器边连成可查询链路；随后退出 Play 不保存，并以 SHA256 复核文件未被改写。

本轮没有做：推力或运动态下的 IMU / LiDAR / TF 联动；正式 `ros2 topic hz`；相机或声呐话题与图像 / 声呐流；把根 TF 写回已保存测试场景或官方 Prefab；传感器噪声、偏置、标定或精度验收；许可证审计。

### 场景与连接条件

- 与已发布运动验收、GNSS 核验使用同一测试场景：`Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`。
- 该文件由官方 `ExampleScene.unity` 另存得到，只在该实例上关闭 `ASVPrimitiveController`，没有把改动 Apply 回官方 Prefab。
- 第 0 段测得该测试场景 SHA256 为 `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`，官方 `marus_boat.prefab` SHA256 为 `e6c360556aa27b0db5aa16b2189f02407840d0b9542a8404e833065828ae56b7`。
- 方案 A 收尾时这两个哈希与第 0 段逐字节一致。

启动方式沿用已发布操作页：先在 `$ROS2_WS` 启动 `marus2_ros_adapter`，再在 Unity 中打开上述测试场景并进入 Play。适配器为回环 `127.0.0.1:30052`。第 1、2 段与方案 A 收尾时，`ss -ltnp 'sport = :30052'` 均空闲。

六个锁定提交与第 0 段核验一致，完整 SHA 如下：

| 仓库 | 完整提交 SHA |
| --- | --- |
| example | `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06` |
| core | `747bcee11adfa0f4bbd60db698b24794ab5581c8` |
| sensors | `c88714d750d0b0d99dcfde77694ec5f37d407ec5` |
| sensors-grpc | `485146512c8011a1586570d635e8f240ee43f667` |
| proto | `807af27a08b242748232c6ef87f0d68a675d2040` |
| adapter | `7af7a0b492bb8c55948a2c839a9f077b7cfe4173` |

### 必须分开的结论类型

| 结论类型 | 本轮是否成立 | 说明 |
| --- | --- | --- |
| 话题存在且类型已核对 | 是（本机实测） | IMU 为 `sensor_msgs/msg/Imu`，LiDAR 为 `sensor_msgs/msg/PointCloud2`（不是 `LaserScan`），`/tf` 为 `tf2_msgs/msg/TFMessage` |
| 发布者与 QoS 已记录 | 是（本机实测） | 上述三话题均由 `marus2_ros_adapter` 发布（1 publisher，`RELIABLE` / `VOLATILE`）；`/tf_static` 为 0 publisher、1 subscriber，适配器只订阅不发布 |
| 消息头时间戳间隔已记录 | 是（本机实测） | IMU 严格 25.000 Hz，LiDAR 严格 10.000 Hz，默认 `/tf` 约 0.988 Hz。这是消息头时间戳间隔，不是设定值本身 |
| 墙钟到达间隔已记录 | 是（本轮 Python 采样，不是正式 `ros2 topic hz`） | IMU 墙钟 24.826 Hz，LiDAR 9.999 Hz，默认 `/tf` 0.971 Hz。不得把本轮结果回写为 GNSS 已补做正式 `ros2 topic hz` |
| 静止样本字段范围已记录 | 是（本机实测） | 只描述该次静止窗口；不得升级为标定或精度通过 |
| 默认 `/tf` 边集已记录 | 是（本机实测） | 仅 3 条边：`marus_boat/base_link -> gps_frame` / `imu_frame` / `lidar_frame`；`TF_HAS_MAP_TO_BASE_LINK=False`；`/tf_static` 为 0 边 |
| 缺少 `map -> base_link` 与相机 / 声呐边的原因 | 源码 / Prefab 只读静态事实，并与实测边集相符 | 官方 Prefab 未在艇体根挂 `TfStreamerGrpc`；四个相机与 `sonar` 默认 `m_IsActive: 0`。这不是测量遗漏 |
| 方案 A 可临时补出根 TF 且可查询 | 是（本机临时实测） | 仅测试场景实例、未保存、未 Apply。不得写成官方示例已持久验收完整 TF 树 |
| IMU / LiDAR 精度、噪声或标定已通过 | 否 | 未设通过阈值，也未做运动态对照 |
| 官方 Prefab 或已保存测试场景已挂根 TF | 否 | 方案 A 为临时验证；收尾 SHA256 与第 0 段一致 |

### 第 0 段：只读锁定核验

时间：2026-11-26 23:55:29 PST（合 2026-11-27 15:55:29 Asia/Shanghai（UTC+8））。本段不进入 Play，不启动适配器。

核验结果：`ERRCOUNT=0`，`WARNCOUNT=0`；`PORT_30052 NO_LISTEN`。六个锁定提交与上表一致。脚本对照的 17 项核心文件 SHA256 全部 `HASH_OK`，13 个指定路径全部 `GIT_CLEAN`。

- **官方 Prefab**：`marus_boat.prefab`（SHA256 `e6c360556aa27b0db5aa16b2189f02407840d0b9542a8404e833065828ae56b7`）。
- **测试场景**：`ExampleScene_Stage1MotionAcceptance.unity`（SHA256 `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`）。
- **说明**：确认：测试场景相对官方示例，仅额外关闭了该实例上的 `ASVPrimitiveController`，没有非预期的传感器或 TF 覆盖。

### 第 1 段：短时连通与消息结构抽查

时间：2026-11-27 02:51 PST（合 2026-11-27 18:51 Asia/Shanghai（UTC+8））。探针时长 3.52 s。无推力，不开 Recording，不保存场景。

话题与发布关系：

| 话题 | 类型 | 发布 / 订阅 | QoS（已记录） |
| --- | --- | --- | --- |
| `/marus_boat/imu` | `sensor_msgs/msg/Imu` | 1 publisher：`marus2_ros_adapter` | `RELIABLE` / `VOLATILE` |
| `/marus_boat/lidar` | `sensor_msgs/msg/PointCloud2`（不是 `LaserScan`） | 1 publisher：`marus2_ros_adapter` | `RELIABLE` / `VOLATILE` |
| `/tf` | `tf2_msgs/msg/TFMessage` | 1 publisher：`marus2_ros_adapter` | `RELIABLE` / `VOLATILE` |
| `/tf_static` | （本段未改写类型名） | 0 publisher，1 subscriber | 适配器只订阅，不发布 |

首帧结构：

- IMU：`frame_id='marus_boat/imu_frame'`；三组 9 元协方差全部为 `0.0`。
- LiDAR：`frame_id='marus_boat/lidar_frame'`；`height=1`，`width=136120`，`point_step=24`，`row_step=3266880`，`is_dense=True`。字段布局为 `XYZIRT`：`x` / `y` / `z` / `intensity` 为 `FLOAT32`；`ring` 为 `UINT16`，偏移 16，其后有 2 字节填充；`time` 为 `UINT32`，偏移 20。
- `/tf`：仅见 3 条边，分别是 `marus_boat/base_link -> gps_frame`、`marus_boat/base_link -> imu_frame`、`marus_boat/base_link -> lidar_frame`。未见 `map -> marus_boat/base_link`。

收尾：`ss -ltnp 'sport = :30052'` 空闲。

说明：第 1 段首帧 LiDAR `width=136120`，第 2 段全程恒定为 `width=136116`。两者都是实测值，这里并列记录，不把其中一侧改写成另一侧，也不在此归因。

### 第 2 段：12.01 s 静止只读采样

时间：2026-11-27 02:57 PST（合 2026-11-27 18:57 Asia/Shanghai（UTC+8））。采样窗 12.01 s。无推力，不开 Recording，不写文件。

**IMU**（296 帧）：

- `header.stamp` 严格 **25.000 Hz**：295/295 个间隔全部为 `0.040000 s`。这与 GNSS 设定 100 Hz、实测消息头间隔约 0.0400 s（约 25.000 Hz）的现象同构。差异原因仍未拆开验证。
- 墙钟到达间隔（本轮 Python 采样，不是正式 `ros2 topic hz`）为 24.826 Hz，中位数 `0.040493 s`。
- 线加速度均值：`ax=-0.448709±0.000008`，`ay=+0.053124±0.000001`，`az=+9.799593±0.000103`；模长 `|a|=9.810004±0.000104 m/s²`。该次静止样本中重力沿 `+Z`。
- 角速度接近 0：`max_abs ≤ 5e-6 rad/s`。
- 四元数恒定 `(-0.022877, 0.002705, 0.000167, 0.999735)`，模长 `1.000000`。
- 全部 296 帧的三组协方差均为 `0.0`。

**LiDAR**（118 帧）：

- `header.stamp` 严格 **10.000 Hz**：间隔全部为 `0.100000 s`。墙钟到达间隔 9.999 Hz，与设定 10 Hz 相符。
- `width=136116`（全程恒定），`is_dense=True`。
- 首帧与尾帧解包均为 **100.00%** 有限点，全零点个数为 `0`。
- 测距 `r ∈ [5.256, 119.999] m`，中位数 `80.985 m`，落在设定范围 `[3, 120] m` 内。
- `x ∈ [-119.66, 119.04]`，`y ∈ [-110.86, 118.98]`，`z ∈ [-43.61, 21.35]`，`intensity ∈ [0, 24]`。
- 命中 99 个 ring（`29..127`）。
- `time_u32` 在同一帧内统一，并跨帧递增：`480668694 -> 480680642`。

**TF**：

- 12 s 内稳定仅 3 条边；每条边 11 帧。
- `header.stamp` 为 0.988 Hz，间隔 `1.000~1.020 s`；墙钟 0.971 Hz。
- 变换恒定：`max_dt ≤ 1e-6 m`。
- `/tf_static` 为 0 边。
- `TF_HAS_MAP_TO_BASE_LINK=False`。

收尾：`30052` 空闲。

### 源码与 Prefab 根因核查（只读静态事实）

以下只描述官方锁定副本与官方序列化中的静态事实，并与第 1、2 段测到的边集对照。不修改任何源码、场景或 Prefab。

- 官方 `marus_boat.prefab` 中，四个相机 `camera_bow` / `camera_stern` / `camera_port` / `camera_starboard` 与 `sonar` 默认 `m_IsActive: 0`。这些对象上的相关组件本身为 `m_Enabled: 1`，官方场景也没有覆盖它们的 `m_IsActive`。Unity 不会对未激活对象调用 `Update`，因此运行时不会为这些传感器发布 `/tf`。这与实测只看到 gps / imu / lidar 三条边相符。
- `TfStreamerGrpc.UpdateVehicle()`（约 L84–102）和 `UpdateTransform()`（约 L252–257）在源码中预留了如下路径：组件挂在艇体根上、未设置 `ParentTransform` 时，按 `Unity2Map` 发布 `map -> {车名}/base_link`。官方 Prefab 与官方场景均未挂载该根组件。`RosConnection.OriginFrameName="map"` 只用于 `TfHandler` 的入站原点管理；`TfHandler.UpdateTf()` 只操作 `RosConnection/TfHandler/tf` 镜像子树，不会反向覆盖艇体 Transform。因此，默认看不到 `map -> marus_boat/base_link`，是官方示例的序列化选择，不是第 1、2 段漏测。

以上静态核对只解释默认边集。它本身不是一次新的运行时验收，也不能代替方案 A 的临时实测。

### 方案 A：临时根 TF 验证

- 时间：2026-11-27 07:31 PST（合 2026-11-27 23:31 Asia/Shanghai（UTC+8））
- 默认 1 Hz，探针 6.02 s。
- 操作范围仅限测试场景实例：在 `ExampleScene_Stage1MotionAcceptance` 的 `marus_boat` 根上临时挂载 `TfStreamerGrpc`，`ParentTransform=None`，发布 `map -> marus_boat/base_link`，频率 1 Hz。
- 退出 Play 时不保存场景，不对官方 Prefab 执行 Apply。

运行时 `/tf` 实测为 4 条边（在原有 3 条传感器边之外增加根边）；每条边 6 帧；`stamp_hz=0.996`，`wall_hz=0.968~0.969`。

根边 `map -> marus_boat/base_link` 该次测得：

- 平移 `t=(-0.0017, -10.0218, -0.1681)`
- 四元数 `q=(-0.0143, 0.0181, 0.7070, 0.7068)`
- RPY `rpy=(0.31°, 2.62°, 90.03°)`
- 前向 `+X` 指向 ENU 正北 `+Y`

- `tf2_ros` 全链路查询全部为 `LOOKUP_OK`：`map -> base_link`、`map -> imu_frame`、`map -> lidar_frame`、`map -> gps_frame` 均解析成功。本稿按终端回传抄录根边的平移、四元数与 RPY
- 子坐标系查询同样成功，但不把由根边与传感器边推算的数值写成单独测得的查询结果。

- 收尾零改动复核：`30052` 空闲
- `marus_boat.prefab` 与 `ExampleScene_Stage1MotionAcceptance.unity` 的 SHA256 与第 0 段逐字节一致。因此，方案 A 只证明官方预留路径在临时挂载时可以工作，并且 `tf2_ros` 能够把根边与既有传感器边连起来
- 当前保存的测试场景与官方 Prefab 均未持久挂载 `map -> marus_boat/base_link`。

### 本项尚未覆盖

以下内容本轮明确没有验收，也不得从已有数字外推为已通过：

- 全推力曲线、水动力模型与动力学精度（其后 2026-11-30 的对称持续施力对照是描述性记录，不是本节当时完成的，也不等于动力学或完整曲线已通过，见 [§对称持续施力对照](#对称持续施力对照)）
- IMU / LiDAR 噪声、偏置、标定与精度指标
- 运动态下 IMU / LiDAR / TF 的联动
- 相机与声呐话题、图像或声呐流
- 把根 TF 持久写入官方 Prefab 或已保存测试场景
- 正式 `ros2 topic hz`（本轮墙钟数字来自 Python 采样）
- 许可证审计（这是本 IMU / LiDAR / TF 工作包当时未做的项。该项已由 2026-11-29 的只读审计工作包另行记录，见 [§开源许可证审计](#开源许可证审计)；不是本节当时完成的，也不等于许可证已通过）

阶段 1 总体仍保持进行中。下一步工作包待定，本节不授权新的试验。

---

## 持久化完整 TF 树验收（工程副本） {#持久化完整-tf-树验收工程副本}

- 整理日期：2026-12-08，时区 Asia/Shanghai（UTC+8）。性质：本机实测（Ubuntu 24.04，Unity 6000.5.11f1，ROS 2 Jazzy）。本节只写结论
- 上一节「IMU / LiDAR 与 TF 树核验」是 2026-11-26 至 2026-11-27 的历史记录，保持原文。

**结论**：阶段 1「持久化完整 TF 树」验收**通过**【本机实测】。通过的是**工程副本**：副本 Prefab 与场景副本保存了根 TF，完全退出 Unity Editor 再重开后，两条 TF 仍能查到。官方 Prefab 与官方场景没有改动。

| 项 | 内容 |
| --- | --- |
| 工程 | `$MARUS_EXAMPLE`（默认路径见详单） |
| 副本 Prefab | `marus_boat_tf_persist.prefab` 根物体添加 `TfStreamerGrpc`（详单见下）【本机实测】 |
| 场景副本 | `ExampleScene_TfPersistAcceptance.unity` 替换船实例为副本 Prefab【用户确认】 |
| 查询 | `127.0.0.1:30052` 启动后用 `tf2_echo` 查 `base_link` 与 `lidar_frame` |
| 第 1 轮 | 两条均打印出变换（19:09–19:16 UTC+8）【本机实测】 |
| 第 2 轮 | 完全退出 Editor 并重开后，两条仍打印出变换【本机实测】【用户确认】 |
| 数值 | 两轮平移数值一致，约 1 Hz（具体数值见详单） |
| 未做 | 未对官方 Prefab 执行 Apply【用户确认】 |

**持久化完整 TF 树验收表详单**
{: .no_toc }

- **工程**：`$MARUS_EXAMPLE`（本机默认 `$HOME/usv-projects/marus2-example`）。
- **副本 Prefab**：由官方 `Assets/Prefabs/marus_boat.prefab` 复制得到 `Assets/Prefabs/marus_boat_tf_persist.prefab`，2026-12-08 18:54（UTC+8）保存；只在副本根物体上添加 `TfStreamerGrpc`：Update Frequency `1`，Parent Transform `None`，Parent Frame Id `map`，Frame Id `marus_boat/base_link`（截图记录）【本机实测】。
- **场景副本**：`Assets/Scenes/ExampleScene_TfPersistAcceptance.unity`，由 `ExampleScene_Stage1MotionAcceptance` 另存，2026-12-08 19:00（UTC+8）保存；场景中的船实例用 `Prefab → Replace…` 换成副本 Prefab【用户确认】。
- **查询**：适配器于 2026-12-08 19:09（UTC+8）启动，运行在 `127.0.0.1:30052`；命令为 `tf2_echo map marus_boat/base_link` 与 `tf2_echo map marus_boat/lidar_frame`；两轮查询时间约 2026-12-08 19:09–19:16（UTC+8）。
- **数值**：`base_link` 平移 `[-0.002, -10.022, -0.168]`；`lidar_frame` 平移 `[0.005, -9.315, 1.051]`；约每秒一条，两轮一致；开头的 `Invalid frame ID "map"` 只出现在第一条消息到达之前，不算失败。

**官方文件完整性**【本机实测】：

| 官方文件 | 运行后 SHA256 | 与锁定值 |
| --- | --- | --- |
| `Assets/Prefabs/marus_boat.prefab` | `e6c360556aa27b0db5aa16b2189f02407840d0b9542a8404e833065828ae56b7` | 一致 |
| `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity` | `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a` | 一致 |
| `Assets/Scenes/ExampleScene.unity` | `b1bc97588fd27cae4280c60bdc8744b3ae22fafca3ecfc069a3e2e244f8c546c` | 一致 |

`TfStreamerGrpc` 脚本 GUID `0fcd8a5895ee1daf39ca9ac1dc1e169d` 在官方 Prefab 中出现 8 次，在副本 Prefab 中出现 9 次，正好多出副本根上新加的 1 个。约 2026-12-08 19:17（UTC+8）收尾核对时，`30052` 端口空闲。

**边界**：

- 这**不**表示动力学 PASS，**不**表示传感器精度已验证，也**不**表示阶段 1 已关闭。
- 按 2026-12-07 的决定，推进曲线、动力学精度、传感器标定 / 精度推迟，不在原版上验收【用户确认】。
- 许可证缺口待用户本人裁定。
  - 2026-12-09 用户已裁定方案 C「分项裁定 + 内部使用」，缺口项仅内部科研使用，不对外分发【用户确认】；
  - 详见 [§许可证裁定（2026-12-09）](#license-decision-20261209)。
- 项目目标是借用并改造这个平台，不是原样使用原版。
- 0.20 s PWM 门禁一项暂停：它是已知现象，规律未定，不是修复，也不是 PASS；`RESULT_OK=True` 不是 PASS。

## 开源许可证审计 {#开源许可证审计}

整理日期：2026-11-29，时区 America/Los_Angeles（PST，UTC-8；文档统一对照 Asia/Shanghai，UTC+8 = PST+16h）。性质：只读盘点与分类草案。本轮不进入 Unity Play，不启动或停止 ROS / 适配器，不修改工程或资产，也不安装或替换依赖。

- 结论只写到这一句：**已完成只读盘点与三类分类，存在明确缺口。
- ** 不得写成许可证缺口已关闭，也不得写成可以无条件再分发。
- 阶段 1 总体仍为进行中。
- 粉色地形、Vulkan 水体缓冲警告、`RNG_CS.compute` 缺少 `#pragma kernel` 仍按 [已知问题清单]({% link docs/issues/known-issues.md %}) 保持未关闭、未归因，**不把它们归因于许可证**。

### 测了什么、没测什么

本轮只做了两件事：

1. 第 0 段本机只读盘点：核对锁定提交、子模块 gitlink / HEAD、`LICENSE` 与清单文件哈希，并列出本机 PackageCache / 工作区差异。Editor 未打开。
2. 第 1 段只读分类：按「可再分发（附条件）」「仅内部研究或受引擎许可约束」「未知待补」归类，不以缺失的 LICENSE 猜测为 Apache-2.0。

- 本轮没有做：法律意见或对外再分发批准
- 摘录用户机器上 PackageCache / 编辑器目录里的 `LICENSE.md` 原文并写成「本机副本许可已核实」
- 为 `usv-docs` 新增项目根 LICENSE，或把首页法律表述改成已确定的最终许可
- 盘点全部传递依赖或整个 ROS 2 Jazzy 发行版
- 修理或重新归因渲染已知问题。

### 第 0 段：本机只读盘点

时间：2026-11-29 00:18:47 PST（合 2026-11-29 16:18:47 Asia/Shanghai（UTC+8））。结果：`ERRCOUNT=0`，`WARNCOUNT=1`。Unity Editor 未打开。这不是新的提交锁定，也不是对整个工作区 HEAD 的全面「干净」声明。

六个已发布锁定提交，以及示例工程钉住的 10 个子模块 gitlink / HEAD，均与已发布锁定表一致：

| 仓库 | 完整提交 SHA |
| --- | --- |
| example | `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06` |
| core | `747bcee11adfa0f4bbd60db698b24794ab5581c8` |
| sensors | `c88714d750d0b0d99dcfde77694ec5f37d407ec5` |
| sensors-grpc | `485146512c8011a1586570d635e8f240ee43f667` |
| proto | `807af27a08b242748232c6ef87f0d68a675d2040` |
| adapter | `7af7a0b492bb8c55948a2c839a9f077b7cfe4173` |
| communications | `2b696845c275df58138d2e50ae8d6b475589ca82` |
| communications-grpc | `a620504e6a1f5f14d7d4be25e5ab53a09cfd8c5b` |
| data-generation | `0071130f40180e99fbd9931e0f3901f48ee211ab` |
| metocean | `922d6eb944f23f062db1304d431dc3e5693d47ec` |
| visualization | `60f94f440932979f746b54c3edc59de53e59ff25` |
| visualization-grpc | `ace1dd8a77e5617c69868eeb9832576d4f0ca1aa` |
| `uuv_sensor_msgs` | `afd677faeaf0f4909e069ad17c9ee34e9a670bae` |
| 适配器所钉 python proto | `ba41c776f845365f9f09edbb291eb658206bfba3` |

根 `LICENSE` 与清单核对：

- **根 LICENSE 同为 Apache-2.0**：example、core、sensors、sensors-grpc、adapter，以及 communications、communications-grpc、data-generation、metocean、visualization、visualization-grpc 的根 `LICENSE` 均为同一份 Apache License 2.0，SHA256 `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4`。
- **NOTICE**：这些仓库均无根级 `NOTICE`。
- **适配器声明**：适配器 `package.xml` 与 `setup.py` 声明 `Apache-2.0`。
- `uuv_sensor_msgs` 根 `LICENSE` 为 BSD 3-Clause，SHA256 `39062aaa27a62a98d519e078b17190c70f365492b6fb5622cc1ca57d4f83eedb`；`package.xml` 为 `license=BSD`。
- `marus2-proto`（`807af27a08b242748232c6ef87f0d68a675d2040`）与适配器 python proto（`ba41c776f845365f9f09edbb291eb658206bfba3`）均无 `LICENSE` / `NOTICE` / SPDX。
- `$MARUS_EXAMPLE/Packages/manifest.json`、`packages-lock.json`、`ProjectSettings/ProjectVersion.txt`（`6000.5.11f1`）与 `.gitmodules` 均为 `HASH_OK`。`manifest.json` 声明 HDRP `17.5.0`。
- `$MARUS_EXAMPLE/Assets/marus2-modules/marus2-core/Plugins/MathNet/MathNet.Numerics.dll` 已 LFS 展开（1,689,600 B，sha256 `7ba1539fe94a12c0c0466415e16d0557684cee579afce1301f7c6760feef7696`），该目录无随附 LICENSE。
- 本机 `$MARUS_EXAMPLE/Library/PackageCache` 中，newtonsoft-json、HDRP、protobuf、grpc.net.client 有 `LICENSE.md`；`com.cysharp.yetanotherhttphandler` 为 0 个许可文件。本文**没有**摘录这些本机 `LICENSE.md` 原文。
- Unity Editor `6000.5.11f1` 目录浅扫（`maxdepth 3`）未找到文件名含 LICENSE / EULA 的项。这只说明未找到文本副本，**不得**写成「无许可」。

- 工作区差异只作边界记录，不自动修理，也**不写成许可证结论**：5 个航标 JPG、`island_terrain.asset` 相对 HEAD 有差异
- `marus2-core` 存在记录器补丁造成的工作区改动
- 另有已发布文档记载的未跟踪测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`。

### 第 1 段：三类分类

分类口径：只有树内（或本机已核实的官方声明）存在明确许可文本时，才进入「可再分发（附条件）」，并且必须写明保留义务。缺失 LICENSE 的项一律不猜成 Apache-2.0。上游公开条款若尚未用本机文件原文复核，须明确标注。

#### 可再分发（附条件）

这不是无条件再分发。

| 范围 | 依据与条件 |
| --- | --- |
| 11 个官方模块（含 6 个子模块） | 根 LICENSE 为 Apache-2.0（哈希已核）；不自动覆盖无声明资产（详单见下） |
| `uuv_sensor_msgs` | BSD 3-Clause（哈希与 `package.xml` 已核），与 Apache-2.0 非同一许可 |
| `CLZF2.cs` | Apache 头 + 内嵌 BSD 风格条款，再分发须同时满足（路径与哈希见详单） |
| 3 个 NuGet 包（json / protobuf / grpc） | 上游 MIT / BSD / Apache-2.0，**待用本机 `LICENSE.md` 复核**（详单见下） |

**可复用模块许可表详单**
{: .no_toc }

- **11 个官方模块**（example、core、sensors、sensors-grpc、adapter 及 6 个子模块）：根 LICENSE 为同一份 Apache-2.0，哈希已核；再分发须向接收方提供许可证副本，保留版权与归属声明，修改过的文件须注明变更；无根级 `NOTICE`，因此目前不因仓库根 NOTICE 触发 Apache §4(d)；已有源码头（典型为 Copyright 2022 LABUST）仍须保留；该根许可**不自动覆盖**同树中无单独声明的资产，或另有内嵌条款的文件。
- **`uuv_sensor_msgs`**：BSD 3-Clause，哈希与 `package.xml` 已核；须保留版权声明、条件清单与免责声明，不得用版权人或贡献者名称背书；这与上述 Apache-2.0 **不是**同一许可证。
- **`CLZF2.cs`**：路径 `$MARUS_EXAMPLE/Assets/marus2-modules/marus2-sensors/Runtime/Lidar/PcdUtils/CLZF2.cs`，哈希 `d929b1e8838b1725ceb2c223083698249c0b4124a0b3d9dfcbc2c6c73f115bc1`；文件顶部有 LABUST 2022 Apache 头，随后另有完整 BSD 风格条款；若再分发该文件，**两类条件都要满足**，不得只引用仓库根 Apache-2.0。
- **3 个 NuGet 包**：`com.unity.nuget.newtonsoft-json` `3.2.2`、`org.nuget.google.protobuf` `3.25.1`、`org.nuget.grpc.net.client` `2.60.0`；本机 PackageCache 有 `LICENSE.md`，但本轮未摘录原文；分类依据是上游公开条款（分别为 MIT、BSD 风格、Apache-2.0），**待用本机文件复核**，不得写成「本机副本许可已核实」。

#### 仅内部研究或受引擎许可约束

| 范围 | 依据与条件 |
| --- | --- |
| Unity Editor `6000.5.11f1` | 专有引擎许可，不是开源许可证。本机浅扫未找到 LICENSE / EULA 文本副本，只说明未找到副本，不写成「无许可」 |
| HDRP `17.5.0`（含其 Water System 等包内能力）及同系列 Unity 包 | 官方包文档指向 Unity Companion License：须持有有效 Unity 引擎许可，才可随用该引擎创作的内容分发；禁止用于竞争分析或开发竞争产品。本机 PackageCache 有 `LICENSE.md`，未摘录原文。不是 Apache-2.0 |

#### 未知待补

补齐随附材料或完成本机原文复核之前，不能写成可再分发，也不得猜成 Apache-2.0。

| 范围 | 缺口 |
| --- | --- |
| `marus2-proto` 与 python proto | 无 LICENSE / NOTICE / SPDX，不可按同组织推断 |
| `Assets/Models/` 与 `Assets/Materials/` | 无单独 LICENSE（具体资产与差异边界见详单） |
| `T200-V16.asset` 等曲线数据 | 无厂商来源或第三方许可说明，不随 `T200.cs` 取得 Apache-2.0 |
| `MathNet.Numerics.dll` | 缺随附 LICENSE 且未核对二进制官方许可文本，未知待补 |
| `RNG_CS.compute` 及无头 `.cs` | 仓库根许可存在，但文件自身无头，待补声明（详单见下） |
| `yetanotherhttphandler` `1.11.5` | 上游公开 MIT，但本机 PackageCache 为 0 许可文件（详单见下） |
| 本站 `usv-docs` | 无项目根 LICENSE；主题 MIT 不自动覆盖文档正文（详单见下） |

**未知待补许可表详单**
{: .no_toc }

- **`marus2-proto` 与适配器 python proto**：无 LICENSE / NOTICE / SPDX；不能因为同组织其他仓库是 Apache-2.0 就推断这两个提交。
- **`$MARUS_EXAMPLE/Assets/Models/` 与 `$MARUS_EXAMPLE/Assets/Materials/`**：包含 Yamaha 快艇、航标、地形、艇体模型与贴图及水体、岩石材质；无单独 LICENSE；航标 JPG 与 `island_terrain.asset` 相对 HEAD 的差异只记录，不作为许可证结论。
- **`T200-V16.asset` 等曲线数据**：`T200.cs` 有 LABUST Apache 头，但曲线资产无厂商来源或第三方许可说明；**不要把资产数据写成已随该文件头取得 Apache-2.0**。
- **`MathNet.Numerics.dll`**：本机已展开且内容哈希与官方 LFS 指针一致，但缺随附 LICENSE；未核对本机副本与上游版本声明；即使上游常见为 MIT，在未核对这一份二进制的官方许可文本之前仍为未知待补。
- **`RNG_CS.compute` 等无头计算着色器及 core 中若干无头 `.cs`**：文件位于 Apache-2.0 仓库内，这一事实不足以把无头文件径自写成已声明 Apache-2.0；可记为：仓库根许可存在，但该文件自身无头，待补声明；不把缺 `#pragma kernel` 归因于许可证。
- **`com.cysharp.yetanotherhttphandler` `1.11.5`**：上游公开为 MIT，且常带 `THIRD-PARTY-NOTICES`；但本机 PackageCache 为 0 个许可文件；不能仅凭上游网页写成「本机副本许可已核实」。
- **本站 `usv-docs`**：有 Just the Docs 的 MIT 副本（`LICENSE-just-the-docs.txt`）与 `NOTICE`，**没有**项目根 LICENSE；既有 `index.md` 写「源码遵循MIT许可证」，`README.md` 对文档内容只写「项目文档」，二者不一致；主题 MIT 不能自动当成文档正文的项目 LICENSE；本轮不把文档内容改写成已确定的最终许可。

传递依赖（适配器 `requirements.txt`、lock 中未点名的其余 NuGet / System.* 包）以及整个 ROS 2 Jazzy 发行版，本轮未逐项闭合，仍视为待补。

### 文档仓库声明的建议改法（本轮不落实为最终许可）

建议在用户另行批准后再做，而不是由本稿擅自确定最终许可：

1. 为 `usv-docs` 增加项目根 `LICENSE`，或用单独、明确的一段把「文档内容许可」与 Just the Docs 主题的 MIT 分开书写。
2. 统一 `index.md` 与 `README.md` 的表述，避免一边写成「源码遵循 MIT」，一边只写「项目文档」。
3. 在上述文件补齐并经审阅之前，任何页面都不要把文档内容写成「已确定的最终许可」。

本稿对首页 / README 只做了最小澄清：去掉把文档源码说成已确定 MIT 的概括，改为记录主题 MIT、缺少项目根 LICENSE，以及上述不一致，并指向本节。没有新增根 `LICENSE` 文件，也没有选定最终许可。

### 本项尚未覆盖

- 用本机 PackageCache / 编辑器目录中的许可文件原文，完成对待复核项的摘录核对
- 为无 LICENSE 的 proto、模型 / 材质、T200 数据来源、MathNet 与无头源文件补齐官方声明
- 确定并另批 `usv-docs` 的项目根 LICENSE 与统一法律表述
- 盘点全部传递依赖与 ROS 2 Jazzy 各包许可证
- 任何形式的「许可证已通过」或对外再分发批准

阶段 1 总体仍保持进行中。本节不授权新的工程试验。

### 许可证裁定（2026-12-09） {#license-decision-20261209}

- **裁定日期**：2026-12-09，时区 Asia/Shanghai（UTC+8）。性质：用户对使用边界的裁定，不是法律意见。
- **裁定**：方案 C「分项裁定 + 内部使用」【用户确认】。
  - 方案 C 于 2026-12-09 约 18:39（UTC+8）选定【用户确认】。
  - 同日约 18:45（UTC+8），用户决定询问邮件暂不发送，只记录裁定【用户确认】。
- **与上一节的关系**：上一节 2026-11-29 的只读盘点与三类分类保持原文；本节只记录其后的用户裁定。

**一、Apache-2.0 官方模块：可借用、可改造**

- **范围**：`marus2-example`、`marus2-core`、`marus2-sensors`、`marus2-sensors-grpc`、`marus2-communications`、`marus2-communications-grpc`、`marus2-data-generation`、`marus2-metocean`、`marus2-visualization`、`marus2-visualization-grpc`、`marus2_ros_adapter`。
- **条件**：
  - 保留许可证与版权声明（LABUST 2022 源码头）；
  - 修改过的文件写明改动。
- **单独条款**：
  - `uuv_sensor_msgs` 是 BSD 3-Clause，与 Apache-2.0 不是同一许可证。
  - `CLZF2.cs` 同时带 Apache 头和内嵌的 BSD 风格条款，两套条款都要满足。
- **引擎许可**：Unity Editor 与 HDRP 受引擎许可 / Unity Companion License 约束，不是 Apache-2.0。

**二、缺口项：仅内部科研使用，不对外分发**

- **范围**：
  - `marus2-proto`，以及适配器固定引用的 Python proto；
  - 示例模型与材质：Yamaha 快艇、航标、地形、`marus_boat` 艇体、水体与岩石材质；
  - T200 曲线数据；
  - `MathNet.Numerics.dll`；
  - 没有许可证头的源文件，如 `RNG_CS.compute`、`ThrusterAsset.cs` 等；
  - YetAnotherHttpHandler。
- **以后**：对外发布前，逐项补授权或替换【用户确认】。

**三、询问原作者**

- 已起草给 LABUST（`labust@fer.hr`，来源为 MARUS 官方 README）的英文询问邮件。
- 草稿已备、暂不发送【用户确认】。

**四、2026-12-09 网页核对：`marus2-proto`**

- 上游 [MARUSimulator/marus2-proto](https://github.com/MARUSimulator/marus2-proto) 的 `main` 分支有 Apache-2.0 `LICENSE`，2021-09-08 首次提交时加入（网页核对）【盒上核对】。
- 生成代码的 `csharp`、`python` 分支没有 `LICENSE`（网页核对）【盒上核对】。
- 本机锁定副本是生成代码树，2026-11-29 盘点为无 LICENSE【本机实测】。
- `main` 的 Apache-2.0 是否同样覆盖生成分支：**未确认**。
- 因此 proto 缺口**仍然存在**，不写成已关闭。

**边界**

- 本节**不是**许可证已通过，也**不是**可无条件再分发。
- 本节不是法律意见。
- 粉色地形、Vulkan 水体警告与 `RNG_CS.compute` 缺 kernel **不归因于许可证**。
- Just the Docs 的 MIT 副本是主题许可证，不是项目许可证。

---

## 对称持续施力对照（窗口规则修订） {#对称持续施力对照}

- **整理日期**：2026-11-30，时区 Asia/Shanghai（CST，UTC+8）。
- **第 0 段**：本机只读核验打印的 `DATE_LOCAL` 为 2026-11-29 17:50:07 PST（America/Los_Angeles，UTC−8；合 2026-11-30 09:50:07 Asia/Shanghai）。
- **第 1 段三份锁定 CSV**：文件名时间戳按本站既有约定视为 UTC：
  - 会话 A `20261130_022620`；
  - 会话 B `20261130_023311`；
  - 会话 C `20261130_024515`；
  - 分别合 2026-11-30 10:26 / 10:33 / 10:45 Asia/Shanghai，也即 2026-11-29 18:26 / 18:33 / 18:45 PST。
- **会话 C 文件修改时间**：2026-11-30 10:50 Asia/Shanghai（= 2026-11-29 18:50 PST）。
- **时区约定**：下文凡引用这些时刻，都带时区，不把仿真 `fixedTime_s` 与墙钟强行对齐，也不把 PST 与 Asia/Shanghai 混写成同一套本地时间。

- **性质**：**本机实测的描述性对照**，仅测试场景。
- **操作**：三次 Play 都走 ROS 话题 `/marus_boat/pwm_out`，退出 Play 时均未保存场景，未覆盖官方 `ExampleScene`，未对 Prefab 执行 Apply。
- **工作包位置**：这是「全推力曲线 / 动力学核验」工作包第 0、1、2 段已经做完记录后的文档整理。
- **不是**：动力学精度通过，完整 *C*(*u*) 曲线通过，许可证通过，也**不是**记录器已修好。
- **窗口规则修订**：是对照方案变更：原第 2 段脚本按设计因启动空 `corrId` 力行打印 `RESULT FAIL_STAGE2_INPUTS` 并失败即停，这一判断仍然成立，不得写成原脚本被强制通过，或记录器缺陷已消除。
- **不设**：通过或失败阈值，也不使用未经核实的稳态闭合公式（例如 *v* = *F* / *c*）。
- **阶段 1**：总体仍为进行中。
- **授权边界**：本节作为 2026-11-30 工作包，不授权新的工程试验，也不授权在当时重开运动记录补丁整改。
- **其后交叉引用**：2026-12-02 已在另行批准的工作包中完成修订版验收，见 [§记录器修订版 rev-20261202-1220](#记录器修订版-rev-20261202-1220)；那一次验收不改写本节原第 2 段失败即停的历史结论。

平台是否在 Scene / Game 视图里看起来已经走平，**用户未说明**。脚本为阅读方便给出的平台标签均为 `yes`，这只是方案建议，**不得**写成用户目视报告，也不得写成验收通过。其中 0.06 档的 `yes` 表示接近零的速度保持平坦，不是有推力的巡航。

### 测了什么、没测什么

本轮只做了四件事：

1. 第 0 段只读锁定核验（2026-11-29 17:50:07 PST（合 2026-11-30 09:50:07 Asia/Shanghai，UTC+8））：对照已锁定仓库提交、测试场景 / Prefab / T200-V16 资产与相关源码哈希，只记录工作区脏标记，不自动改文件来消除告警。
2. 第 1 段三次 Play 会话：按持续发布方法采集对称档位的步骤记录 CSV，并锁定文件名、字节数与 SHA256。会话 A 与会话 C 各档在 CSV 中见到显式三零；会话 B 的显式三零未确认，不重做 0.18。
3. 原第 2 段离线对照：先核三份锁定 CSV 哈希通过，随后按原规则因会话 A 力记录缺少 `corrId` 打印 `RESULT FAIL_STAGE2_INPUTS` 并失败即停。这是设计如此，不是已被修正的故障。
4. 窗口规则修订后的描述性对照：在新的门禁下忽略「首条 `input` 之前」的空 `corrId` 启动力行，生产跑打印口令 `RESULT STAGE2_WINDOW_REV_REPORT`。下文数字均按该次完整生产日志抄录，不另编阈值。

- 本轮没有做：对称差动 `[0.12, −0.12, 0]`
- 解释 `velX` 与 `posX` 差异的机制
- 闭合许可证缺口
- 相机或声呐流
- 把记录钩子改掉后重跑
- 把窗口规则修订写成记录器问题已关闭
- 完整 *C*(*u*) 曲线或动力学精度验收
- 把 T200 曲线数据改标为 Apache-2.0。粉色地形、Vulkan 缺少 `_WaterCameraHeightBuffer` / `_WaterLine`，以及 `RNG_CS.compute` 缺少 `#pragma kernel`，仍为已知非阻塞问题，**不归因于本包**。

### 必须分开的结论类型

| 类型 | 指什么 | 本轮怎么用 |
| --- | --- | --- |
| 本机实测 | 三份锁定 CSV 里读到的指令、力、速度、位移、航向、时间窗，以及第 0 段只读核验打印的结果 | 作为本专节的事实来源 |
| 对照基线 | T200-V16 近邻点、已发布短脉冲 `forceReq_N`、官方 Prefab 水动力 / 阻尼序列化值、第 1 段回传发布次数 | 只作对照，不是通过标准 |
| 方案建议 | 施力窗 / 末段切分，以及平台标签 `yes` / `no` / `unclear` 的描述规则 | 便于阅读，不是验收阈值，也不是已验收规程 |
| 未验证 | 稳态闭合公式、动力学精度、完整 *C*(*u*) 已验收、许可证已通过、会话 B 的显式三零、用户目视平台 | 不得从已有数字外推为已通过 |

船体前向速度 *v*<sub>fwd</sub> 用 `motion_pre_solve` 的姿态四元数，把世界系速度投到船体前向，约定与已发布 [§推进与转向闭环核验](#推进与转向闭环核验) 相同。不要把旧短脉冲约 0.20 s 的峰值速度当成稳态。

### 场景与输入条件

- 复用已另存的测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`（SHA256 `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`）。仅额外关闭 `ASVPrimitiveController`。三次会话均未覆盖保存原 `ExampleScene`，未对 Prefab 执行 Apply，也没有与 WASD 混用。官方 `marus_boat.prefab` SHA256 `e6c360556aa27b0db5aa16b2189f02407840d0b9542a8404e833065828ae56b7`。
- 官方 Prefab 根物体 `marus_boat` 的 YAML 序列化值为 `m_Mass` 300、`m_LinearDamping` 0.5、`m_AngularDamping` 4、`m_UseGravity` 1。这只是对照基线，**不是**已接受的模型参数。测试场景对 ASV 的覆盖为 0；官方 `ExampleScene` 无覆盖；两场景都不覆盖 Rigidbody（继承 Prefab）。子节点 `imu` 另有独立刚体质量 0.01，不得当作艇体参数。
- Unity Editor 6000.5.11f1，路径写 `$HOME/Unity/Hub/Editor/6000.5.11f1/`。工程 `$MARUS_EXAMPLE`（本机默认 `$HOME/usv-projects/marus2-example`）。ROS 2 Jazzy。`ROS_DOMAIN_ID` 未设置。适配器为回环 `127.0.0.1:30052`，工作目录 `$ROS2_WS`（本机默认 `$HOME/marus2_ws`）。
- 固定步长约 0.02 s（`value_s=0.0199999929`），仅作对照提及。
- 输入路径：`std_msgs/msg/Float32MultiArray` 话题 `/marus_boat/pwm_out`。持续方法为 `timeout -s INT 10 ros2 topic pub -r 10`，并带 `--wait-matching-subscriptions 1 --max-wait-time-secs 10` 与 reliable / volatile QoS。外层 `timeout 10` 含等待订阅者的时间，因此典型发布次数是 92–93，而不是 100，不能写成正好施力 10.0 s。显式归零仍用历史上已测过的 `--once --keep-alive 1`。**停止发布不等于归零。**
- 同目录 2026-11-25 / 2026-11-26 的旧短脉冲 CSV **不当作**本包持续施力结果。已发布短脉冲的力对照见 [§推进与转向闭环核验](#推进与转向闭环核验)（PR #9，`8f12540bbce57d850f539c117708ba16a14f8e2a`），可以引用，不必重证「已记录到运动」。

### 第 0 段：只读锁定核验

时间：2026-11-29 17:50:07 PST。结果：`ERRCOUNT=0`，`WARNCOUNT=2`（example 工作树脏；core 中 1153 记录钩子脏）。脏标记只记录，不自动改文件以求通过。口令 `RESULT PASS_STAGE0_READONLY`。第 0 段准备包 zip SHA256 `497d8eeab8cfded8034c40cbe0eb314ab33539757e6de3f9924dc04c44b43a77`；脚本 `stage0_dynamics_readonly_check.sh` SHA256 `53456a7eb39d8f6e28d8bf755da1832f57799d0869ff7ca5c2d7ebf38ad94545`。
时区换算：上述 2026-11-29 17:50:07 PST 合 2026-11-30 09:50:07 Asia/Shanghai（UTC+8）。

锁定仓库提交与已发布锁定表一致：

| 仓库 | 完整提交 SHA |
| --- | --- |
| example | `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06` |
| core | `747bcee11adfa0f4bbd60db698b24794ab5581c8` |
| sensors | `c88714d750d0b0d99dcfde77694ec5f37d407ec5` |
| sensors-grpc | `485146512c8011a1586570d635e8f240ee43f667` |
| proto | `807af27a08b242748232c6ef87f0d68a675d2040` |
| adapter | `7af7a0b492bb8c55948a2c839a9f077b7cfe4173` |
| communications | `2b696845c275df58138d2e50ae8d6b475589ca82` |
| communications-grpc | `a620504e6a1f5f14d7d4be25e5ab53a09cfd8c5b` |
| data-generation | `0071130f40180e99fbd9931e0f3901f48ee211ab` |
| metocean | `922d6eb944f23f062db1304d431dc3e5693d47ec` |
| visualization | `60f94f440932979f746b54c3edc59de53e59ff25` |
| visualization-grpc | `ace1dd8a77e5617c69868eeb9832576d4f0ca1aa` |
| 适配器所钉 python proto | `ba41c776f845365f9f09edbb291eb658206bfba3` |
| `uuv_sensor_msgs` | `afd677faeaf0f4909e069ad17c9ee34e9a670bae` |

- **T200-V16 资产 SHA256**：`cb44f16d711ad0a644894245a961a913602a67288a7b1c58eee4405e0f170114`。
- **`T200.cs` SHA256**：`32db47fb8757aa2263cddf4012699b45c3fa3386761478aee6a7598fd91a3ed6`。
- **资产形态**：约 201 个关键点，时间约 −0.99 至 1.0099986，输出约 −11.55 至 14.65 kgf；wrap mode 2；零键跨约 −0.09000057 至 +0.10999930；*u*=+0.06 时 *C*=0；曲线在 ±0.12 **不是**奇对称。
- **许可证**：这些曲线数据可作为工程对照基线，但许可证仍为未知待补，**不得因为 `T200.cs` 有 LABUST 头就写成资产数据已取得 Apache-2.0**。分类口径见 [§开源许可证审计](#开源许可证审计)。

- 官方无挂钩 `BoatPhysics.cs` SHA256 `50397389f2cd11c63636b51ea02e93f6d8297a0ffbcd5cf320556ce3831bcabf`
- 1153 钩子副本 SHA256 `e4aad7ce765149a03cc76c03ada50a7fddb789c1f2a512791f5f1fb201694653`。第 0 段对两者都记为 `HASH_OK`，只记录，不自动回退。在已阅读的官方 `BoatPhysics` / `BoatPhysicsMath` 入口中，没有可直接当作验收公式的稳态速度闭合式。

### 第 1 段：三次 Play 会话与锁定 CSV

步骤记录 CSV 仍写在 `$HOME/.config/unity3d/LABUST/marus2-example/usv-records`。原始 CSV 不作为本站公开附件；下表以文件名、字节数和 SHA256 标识。文件名中的时间戳按本站既有约定视为 UTC。

| 会话 | 字节数 | 首条 `input` `fixedTime_s` | 三零 | 文件与 SHA256 |
| --- | ---: | ---: | --- | --- |
| A（0.12 + 确认三零） | 2,042,194 | 63.299980 s | 已确认 | 见下方详单 |
| B（0.18，无确认三零） | 1,391,242 | 13.640000 s | 未确认（不重做 0.18） | 见下方详单 |
| C（其余档位 + 各档三零） | 9,150,996 | 143.679900 s | 各档已确认 | 见下方详单 |

**对称持续施力 CSV 表详单**
{: .no_toc }

- **会话 A（0.12 + 确认三零）**：原文件名 `usv_step_20261130_022620_674_85484ca8ac9c4578bf1ee4538e433a74.csv`；SHA256 `e643e2e2c3dbf6e5bedfada73c8fe9cb0526c93e29546b8de63c758d4c38b6e2`。
- **会话 B（0.18，回传与 CSV 均无确认三零）**：原文件名 `usv_step_20261130_023311_428_36da6355336043e29148b21a518a5dc9.csv`；SHA256 `5671bf5dec295c2166520dd02676a25863bffa55b961acd6db8164855c3f6320`；三零未确认（`UNCONFIRMED_ZERO`），不重做 0.18。
- **会话 C（其余档位 + 各档三零）**：原文件名 `usv_step_20261130_024515_722_cf731e0085ba4b83bea2145779235a7f.csv`；SHA256 `930fff9983c7da7f0ab39f50b18cafd1e0f4685743ed0392f939d5c657b50807`。

会话 C 的修改时间为 2026-11-30 10:50 Asia/Shanghai。三次会话退出 Play 时均未保存场景；端口 30052 已释放；无新增 Console 红字。同目录旧短脉冲 CSV 只作忽略清单，不纳入本表。

- 会话 B 在施力超时之后，前向速度由约 0.060690 m/s 衰减到 0（观察窗 `t=22.939990 .. 48.979980` s，结束时 *v*<sub>fwd</sub> 为 −0.000000 m/s）
- 这只说明后来衰减到了 0，**不得写成已确认归零**。
- 停止发布或力超时（约 0.20 s）都不是显式三零。

### 原第 2 段离线对照按设计失败即停

- 原离线对照包 zip SHA256 `c16d3a2e14c77151ed0c37284734ef2b7e193fc3ed4b2781c1970fe20671b7f7`（本轮未覆盖）
- 原辅助脚本 `stage2_dynamics_offline_compare.py` SHA256 `81f3c5569e842e4f37a498ddbf2570d4d3fa2960d293107e487900fa969c8fec`。
- 生产跑在三份 CSV 均 `HASH_OK` 之后，打印 `RESULT FAIL_STAGE2_INPUTS`（会话 A：力记录缺少 `corrId`）
- 失败即停是原门控的设计，不要描述成已被修正。

- **诊断（只记录，不是「已经修好」）**：
  - 空 `corrId` 力行只出现在进入 Play 后的 0.00–0.20 s，并且全部早于该会话首条 `input`；
  - 首条指令之后的力行都有 `corrId`。
- **原因（1153 钩子）**：`Thruster.FixedUpdate` 在 `TimeSinceForceRequest <= 0.2f` 时写 `force_before` / `force_after`，启动时 `TimeSinceForceRequest` 默认为 0；缓存为空时 `LastCorrId` 返回空串。
- **`motion_pre_solve`**：在整个会话里 `corrId` 为空，是既有的按船体 `rbInstanceId` 对齐方式，不是原脚本失败的原因。
- **当时边界**：记录钩子整改在当时是另一项工作，本包（2026-11-30）不重开。
- **其后**：2026-12-02 已在另行批准的工作包中，把记录器从 1153 增量升级为修订版 rev-20261202-1220，并完成本机四道验收；该次实采中，`force_before` / `force_after` / `force_hold_expired` 的空 `corrId` 行数为 0。
- **不改写**：这不改写上面作为 2026-11-30 记录的原第 2 段失败即停结论，也没有重跑原离线对照脚本。
- **详见**：[§记录器修订版 rev-20261202-1220](#记录器修订版-rev-20261202-1220)。

### 窗口规则修订与生产对照报告

- 窗口规则修订包 zip SHA256 `b17f4e42c70bc698c4abf1084916c60da8612f6892a578de8bdc2449bf025221`（本轮未覆盖）。规则：忽略 `corrId` 为空、且 `fixedTime_s` **严格早于**本会话首条 `input` 的 `force_before` / `force_after`
- 若空 `corrId` 力行出现在首条指令之时或之后，仍失败即停。新门禁为 `CONFIRM_USV_DYNAMICS_STAGE2_WINDOW_REV=YES`。成功口令是 `RESULT STAGE2_WINDOW_REV_REPORT`，不是动力学或曲线达标。

生产跑已在工程机完成，三份 CSV 均为 `HASH_OK`，口令为 `RESULT STAGE2_WINDOW_REV_REPORT`。下列数字均按该次完整生产日志抄录。

- 三份文件均为 33 列，与记录器 1153 的 `UsvStepLog.Header` 一致。船体 `rbInstanceId` 三份同为 `568105589213753638`（取自力行
- CSV 本身不能证明 GameObject 名称是 `marus_boat`）。该标识与 2026-11-25 已发布短脉冲会话中的 `568105589213755872` 不同，只作记录，不写成缺陷，也不用来证明名称。

- **忽略行数**：三个会话都忽略了 66 条空 `corrId` 力行（`force_before` / `force_after` 各 33 条，合 11 步 × 3 个推进器），`ignored_t=[0.000000, 0.200000]`，全部严格早于该会话首条 `input`。
- **生产日志**：写明「全部被忽略行均严格早于首条 input」；日志正文没有出现 `at_or_after=` 这一字段名，故这里不把该字段名写成日志原样输出。
- **被忽略行内容**：`forceReq_N` 全部为空；`forceX` / `forceY` / `forceZ` 全部为 0.000000（本摘要覆盖全部被忽略行，包括此前未逐条核对的 0.02–0.20 s）。
- **边界**：这不是记录器已修好。

指令前船体垂向速度 `velY` 峰值：会话 A −1.251403 m/s（样本 3165），会话 B −1.240311 m/s（样本 682），会话 C −1.252716 m/s（样本 7184）。这大于此前已发布材料里提到的约 0.14–0.16 m/s 启动垂向瞬态，**不得当成推力平台**。

- **左右对称**：左右两路请求推力相同，艏侧保持 0。
- **有短脉冲对照的档位**：持续施力的 `forceReq_N` 与已发布值在打印的 6 位小数上相差 0（`minus_prior=0.000000` N）。
- **无短脉冲对照的档位**：0.48、0.72、1.00 没有短脉冲对照，读数落在 T200 近邻区间内、稍高于下沿，只记录、不当作通过。
- **0.06**：位于官方零关键点区间（约 −0.09000057 至 +0.10999930），力为 0，这是死区预期，不得当成应当产生推力。
- **对照来源**：对照用的 T200 近邻点来自第 0 段只读关键点乘 9.80665，不是本机对 Unity `AnimationCurve.Evaluate` 的现场重测；曲线数据许可证仍待补，不得写成 Apache-2.0。

| 档位 | 会话 | 左右 `forceReq_N`（N） | T200 近邻（N） | 短脉冲（N） | 施力窗（s） | 末段 2s velZ（m/s） | 窗内 dZ（m） | 三零 | 平台 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| <span class="nowrap">0.12</span> | A | <span class="nowrap">1.961417</span> | <span class="nowrap">1.961330</span><br><span class="nowrap">2.451662</span> | <span class="nowrap">1.961417</span> | <span class="nowrap">9.4000</span> | <span class="nowrap">0.018751</span> | <span class="nowrap">0.150115</span> | <span class="nowrap">已确认</span> | yes |
| <span class="nowrap">0.18</span> | B | <span class="nowrap">6.374398</span> | <span class="nowrap">6.374322</span><br><span class="nowrap">7.354988</span> | <span class="nowrap">6.374398</span> | <span class="nowrap">9.2800</span> | <span class="nowrap">0.060580</span> | <span class="nowrap">0.478230</span> | <span class="nowrap">未确认</span> | yes |
| <span class="nowrap">0.24</span> | C | <span class="nowrap">11.768060</span> | <span class="nowrap">11.767980</span><br><span class="nowrap">12.748645</span> | <span class="nowrap">11.768060</span> | <span class="nowrap">9.3399</span> | <span class="nowrap">0.110690</span> | <span class="nowrap">0.881789</span> | <span class="nowrap">已确认</span> | yes |
| <span class="nowrap">0.36</span> | C | <span class="nowrap">26.968430</span> | <span class="nowrap">26.968287</span><br><span class="nowrap">28.439285</span> | <span class="nowrap">26.968430</span> | <span class="nowrap">9.2800</span> | <span class="nowrap">0.248342</span> | <span class="nowrap">1.962576</span> | <span class="nowrap">已确认</span> | yes |
| <span class="nowrap">0.48</span> | C | <span class="nowrap">45.110740</span> | <span class="nowrap">45.110590</span><br><span class="nowrap">46.581587</span> | 无 | <span class="nowrap">9.3800</span> | <span class="nowrap">0.407204</span> | <span class="nowrap">3.268758</span> | <span class="nowrap">已确认</span> | yes |
| <span class="nowrap">0.72</span> | C | <span class="nowrap">86.789090</span> | <span class="nowrap">86.788853</span><br><span class="nowrap">88.259850</span> | 无 | <span class="nowrap">9.0800</span> | <span class="nowrap">0.749366</span> | <span class="nowrap">5.876054</span> | <span class="nowrap">已确认</span> | yes |
| <span class="nowrap">−0.12</span> | C | <span class="nowrap">−2.451649</span> | <span class="nowrap">−2.451662</span><br><span class="nowrap">−2.451662</span> | <span class="nowrap">−2.451649</span> | <span class="nowrap">9.0600</span> | <span class="nowrap">−0.022834</span> | <span class="nowrap">−0.167116</span> | <span class="nowrap">已确认</span> | yes |
| <span class="nowrap">0.06</span> | C | <span class="nowrap">0.000000</span> | <span class="nowrap">0.000000</span><br><span class="nowrap">0.000000</span> | 无 | <span class="nowrap">9.3200</span> | <span class="nowrap">−0.000001</span> | <span class="nowrap">−0.000098</span> | <span class="nowrap">已确认</span> | yes |
| <span class="nowrap">1.00</span> | C | <span class="nowrap">143.177200</span> | <span class="nowrap">143.177090</span><br><span class="nowrap">143.667422</span> | 无 | <span class="nowrap">9.2200</span> | <span class="nowrap">1.195587</span> | <span class="nowrap">9.598750</span> | <span class="nowrap">已确认</span> | yes |
{: .force-compare }

- 表头缩写（仅排版，含义不变）：**短脉冲** = 已发布短脉冲
- **末段 2s velZ** = 末段 2 s 前向速度均值
- **窗内 dZ** = 施力窗前向位移 dZ
- **平台** = 平台标签（方案建议，不是验收）。T200 近邻上下沿改为两行显示
- 数字与「已确认 / 未确认」加 nowrap，避免中间断行，必要时整表横向滚动。**数字与含义未改。**

- 施力窗按 CSV 实际 `force_before` / `force_after` 起止计算，约 9.06–9.40 s，**不要写成 10.0 s**。位移取该档施力窗内的 `dZ`（生产日志打印值）。0.06 档的位移与末段速度都接近零
- 这里的平台标签 `yes` 只表示近零平坦，不是有推力巡航。平台标签均为方案建议，不是验收。

高档横向位移与航向变化随之增大，只记录，不外推成已经核清的侧漂动力学：0.72 档施力窗内 dX=0.037992 m、Δyaw=0.336052°；1.00 档施力窗内 dX=0.140066 m、Δyaw=0.462236°。

CSV 批次次数与第 1 段 CLI 回传不完全一致，以本次 CSV 为准，只记录，不改写成缺陷：

| 档位 | CSV 批次 | 第 1 段 CLI 回传（约） |
| --- | ---: | ---: |
| 0.12 | 93 | 93 |
| 0.18 | 92 | 93 |
| 0.24 | 93 | 93 |
| 0.36 | 91 | 93 |
| 0.48 | 93 | 93 |
| 0.72 | 90 | 93 |
| −0.12 | 91 | 92 |
| 0.06 | 92 | 92 |
| 1.00 | 90 | 93 |

- 会话 C 中段归零后、下一档开始前，残余速度可以非零，并随前一档增大。只记录，不外推：0.72 档显式三零之后、−0.12 档开始前，该观察窗结束时 `velZ=0.006407` m/s、*v*<sub>fwd</sub>=0.006401 m/s
- −0.12 档施力窗开始时 `velZ=0.006319` m/s、*v*<sub>fwd</sub>=0.006313 m/s。

### 本项尚未覆盖

以下内容本轮明确没有验收，也不得从已有数字外推为已通过：

- 动力学精度、完整 *C*(*u*) 曲线，或任何新发明的通过 / 不通过阈值
- 把窗口规则修订写成原脚本被强制通过，或记录器缺陷已消除
- 把脚本平台标签或接近零的平坦速度写成用户目视报告，或有推力巡航已验收
- 把会话 B 力超时后的速度衰减写成已确认归零
- 把启动垂向瞬态或高档横向 / 航向变化写成已核清的侧漂或垂向动力学
- 对称差动 `[0.12, −0.12, 0]`，以及用 `velX` 解释横向 `posX` 变化的机制
- 许可证缺口闭合；T200 曲线数据仍为未知待补，不得标成 Apache-2.0
- 相机 / 声呐流；把记录钩子改掉后重跑
- 粉色地形、Vulkan 水体缓冲警告与 `RNG_CS.compute` 缺 kernel：保持未关闭、未归因，不作为本包失败条件

阶段 1 总体仍保持进行中。下一步工作包待定，本节不授权新的试验。

---

## 已知现象

### 渲染相关

| 现象 | 影响 | 状态 |
|:-----|:-----|:-----|
| 播放时地形粉色块 | 视觉，待查 | 记录中 |
| Vulkan 报缺少水面高度缓冲 | 控制台警告 | 记录中 |
| `RNG_CS.compute` 缺少 `#pragma kernel` | 编译警告 | 记录中 |

- **再次出现**：2026-11-25 测试场景在运动验收、其后 GNSS 核验，以及同日晚间推进与转向三次 Play 中均再次出现粉色地形与上述 Vulkan 警告，不作为新错误，也未自动消失。
- **Console**：上述会话的 Console 错误计数均为 0；推进与转向三次 Play 各有 4 条既知 Vulkan 警告。
- **失败条件**：这些现象不作为 GNSS 包或推进核验的失败条件。
- **详见**：[已知问题清单]({% link docs/issues/known-issues.md %})。

- **IMU / LiDAR / TF（2026-11-26 至 2026-11-27）**：是另一次静止、无推力采样，不是对上述粉色地形或 Console 条目的复测。本轮没有把渲染或 Console 现象写成新的结论。
- **许可证审计（2026-11-29）**：同样不是对这些渲染或 Console 条目的复测，也不把它们归因于许可证。
- **对称持续施力（2026-11-30）**：三次 Play 收尾记录为无新增 Console 红字，仍不把粉色地形、Vulkan 水体警告或 `RNG_CS.compute` 缺 kernel 归因于本包，三条渲染条目保持未关闭；分类时只记录了 `RNG_CS.compute` 等文件是否有许可声明，见 [开源许可证审计](#开源许可证审计)。
- **频率同构**：IMU 消息头时间戳间隔再次测到严格 25.000 Hz，与 GNSS 设定 100 Hz、实测约 25.000 Hz 的现象同构；原因仍未拆开。
- **默认 TF**：只有 3 条传感器边、没有 `map -> marus_boat/base_link`，已由源码 / Prefab 只读核对与方案 A 临时验证分开记录，见 [IMU / LiDAR 与 TF 树核验](#imu-lidar-tf-树核验)。

{: .warning }
现象影响待查，**未归因于显卡驱动**。

---

## 验证边界说明

「历史验证数值」与早期连接、GPS 消息、键盘记录仍为 2026-11-24 交接基线。备份路径只以文字给出，不做可点击的日志链接。制作早期页面时未直接读取该备份目录。

「阶段 1 测试场景运动验收」为 2026-11-25 本机实测，依据已上传的四份 CSV 与当时终端、截图回传。CSV 只以可移植路径和 SHA256 标识，原始文件不作为本站公开附件。

「GNSS / GPS 精度、发布频率与坐标系约定」为同日稍后的本机实测，依据当时终端输出与 Play 中 Inspector / 编辑器截图。截图随文档仓库提供；适配器与 `ros2` 终端全文不作为公开附件。墙钟 `hz` 未测到，补测须另批。

「推进与转向闭环核验（离散短脉冲）」为同日晚间的本机实测，依据已上传的三份 CSV 与当时终端、Console 回传。CSV 只以可移植路径和 SHA256 标识，原始文件不作为本站公开附件。曲线图随文档仓库提供。

- 「IMU / LiDAR 与 TF 树核验」为 2026-11-26 至 2026-11-27 的本机实测，依据当时终端回传原数整理，不设达标阈值。
- 原始终端全文不作为本站公开附件。
- 本轮墙钟数字来自 Python 采样，不是正式 `ros2 topic hz`，也不能回写为 GNSS 墙钟已测到。
- 方案 A 为未保存的临时挂载，已保存测试场景与官方 Prefab 均未持久挂载 `map -> marus_boat/base_link`。

- **「对称持续施力对照（窗口规则修订）」**：为 2026-11-29 至 2026-11-30 的本机实测与描述性对照，依据第 0 段只读核验、三份锁定 CSV 与窗口规则修订生产日志整理，不设通过阈值。
- **时间**：第 0 段时间为 2026-11-29 17:50:07 PST；会话 C 文件修改时间为 2026-11-30 10:50 Asia/Shanghai。
- **附件**：CSV 只以可移植路径和 SHA256 标识，原始文件与生产日志全文不作为本站公开附件。
- **原第 2 段**：`RESULT FAIL_STAGE2_INPUTS` 按设计仍然成立。
- **边界**：这不是动力学、完整曲线或许可证通过，也不是记录器已修好。

- **「记录器修订版 rev-20261202-1220」**：为 2026-12-02 的本机实测，时区 Asia/Shanghai（CST，UTC+8）。
- **依据**：纯 C# 508 项检查、原工程三文件增量应用、Unity 6000.5.11f1 无头编译日志，以及一次 Play + ROS2 实采 CSV 整理。
- **附件**：CSV、备份目录与 Editor.log 只以可移植路径和 SHA256 标识，原始文件与日志全文不作为本站公开附件。
- **边界**：这不是动力学、完整曲线或许可证通过，也不表示记录器全部问题已关闭。

{: .note-title }
> 内容来源
>
> - **验证记录表**: 迁移自原 `results.md` §已有验证记录；2026-11-25 按测试场景本机实测更新速度 / 位移一行
> - **推进力单位**: 迁移自原 `units.md` §定义
> - **历史验证数值**: 迁移自原 `units.md` §历史记录中的一个输入点；同日补记 CSV 六位小数核对，不替换历史来源
> - **阶段 1 测试场景运动验收**: 2026-11-25 本机实测。整理时对照已上传文件复核了四份 CSV 的字节数、SHA256、行数与输入组
> - **GNSS / GPS 精度、发布频率与坐标系约定**: 2026-11-25 同日稍后本机实测。整理时按回传终端与截图原数抄录，未改数，也未把纬度差换算成米作为结论
> - **推进与转向闭环核验（离散短脉冲）**: 2026-11-25 同日晚间本机实测。整理时对照已上传三份 CSV 复核了字节数、SHA256、行数、指令组与离散点数值，不设通过阈值
> - **IMU / LiDAR 与 TF 树核验**: 2026-11-26 至 2026-11-27 本机实测，含第 0 段只读锁定核验、第 1 段短时结构抽查、第 2 段 12.01 s 静止采样，以及方案 A 临时根 TF 验证。整理时按回传终端原数抄录，未改数，不设通过阈值。原始终端全文不作为本站公开附件
> - **开源许可证审计**: 2026-11-29 只读盘点与三类分类。结论是已完成盘点并存在明确缺口，不是验收通过
> - **对称持续施力对照（窗口规则修订）**: 2026-11-29 至 2026-11-30 本机实测。整理时按第 0 段锁定结果、三份 CSV 的字节数 / SHA256，以及窗口规则修订生产日志原数抄录，未改数，不设通过阈值。原第 2 段失败即停仍按设计记录。原始 CSV 与生产日志全文不作为本站公开附件
> - **已知现象**: 迁移自原 `results.md` §已知现象；同日补记再次出现，未改归因。2026-11-27 仅交叉引用 IMU 25.000 Hz 与默认 TF 边集，不把本轮写成对粉色地形或 Console 的复测
> - **验证边界说明**: 迁移自原 `results.md` §验证边界说明，并区分历史基线与本次实测
> - **记录器局部验证**: 2026-11-25 已审阅证据。原始终端、Console 全文与 Editor.log 不作为公开附件。本节历史结论保持原样，仅把当时的升级脚本写全名为 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py`，以免与修订版 rev-20261202-1220 混淆
> - **记录器修订版 rev-20261202-1220**: 2026-12-02 本机实测。整理时按已验收的四道门禁原数抄录，未改数。原始 CSV、备份目录与 Editor.log 全文不作为本站公开附件

---

## 记录器局部验证

- **整理日期**：2026-11-25，时区 America/Los_Angeles（PST，UTC-8；文档统一对照 Asia/Shanghai，UTC+8 = PST+16h）。
- **范围**：本节只记录自研步骤记录器的局部验证。
- **时间换算**：带 `Z` 的时间是 UTC，换算 PST（UTC-8）时减 8 小时；换算 Asia/Shanghai（UTC+8）时加 8 小时。CSV 与 run id 里的时间戳同样是 UTC。
- **版本名**：1043、1153、1220、0055、1317 只是标识，不能据名称推算日期。
- **命名易混**：这里的 1220 指当时用于 1043→1153 的升级脚本 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py`。
- **易混点**：**不是** 2026-12-02 的记录器修订版 rev-20261202-1220。 后者见 [§记录器修订版 rev-20261202-1220](#记录器修订版-rev-20261202-1220)。

- 路径只用占位符：`$MARUS_EXAMPLE`（原示例工程）、`$ISOLATION_PROJECT`（独立隔离工程）、`$UNITY_EDITOR`（本机 Unity 6000.5.11f1）、`$EVIDENCE_DIR` 与 `$RECORDS_DIR`（该隔离工程对应的证据目录与 CSV 目录）
- 本轮隔离验证不依赖 `$ROS2_WS`。

### 范围与边界

记录器是 `UsvStepLog` / `UsvMotionRecorder`。已审阅通过的范围是：1153 的纯逻辑测试与政策门禁；在 `$MARUS_EXAMPLE` 由 1043 升级到 1153 并完成编译；在 `$ISOLATION_PROJECT` 完成手动阶段和四次自动计划。

原示例工程在本阶段早期已经备份、升级并编译。此后的隔离测试不再触碰该工程已有的未保存场景。

受控力日志只调用公开记录接口，不调用 `AddForce`。这是合成记录。连接、推进求值与施力调用链、本地键盘等已有结论仍以本节之前的历史记录为准。本轮没有覆盖的项目，不把那些已有结论改写成未实现。

### 编译失败与 1153 修订

1043 的纯逻辑测试通过 **162** 项检查（checks，不是测试方法数）。该版本第一次在原工程用 Unity 6000.5.11f1 编译时失败：11 处 `GetInstanceID()` 被编译器按已弃用接口报出 **CS0619**，分布为控制器 4 处、推进器 6 处、记录器 1 处。

- **API 变更**：1153 改为官方 `GetEntityId()`，写盘前用 `EntityId.ToULong` 转为 `ulong` / `ulong?`。
- **纯逻辑重测**：**196** 项检查通过，结束行为 `ALL PASS (196 checks)`，退出码 0。
- **编译器**：mcs 与 mono 6.8.0.105（这是编译器版本）。
- **范围**：仍是 `UsvStepLog` 与政策门禁，不含 Unity 包装。
- **警告**：测试过程中有一条 CS0219 警告，已记录，不构成失败。
- **不可替代**：196 与 162 分属 1153 与 1043，不能互相替代。
- **附件**：原始终端已审阅，未作为公开附件。

### 原工程应用与编译

- **升级脚本**：`apply_usv_upgrade_1043_to_1153_rev20261124_1220.py` 已在 `$MARUS_EXAMPLE` 执行 1043→1153：终端成功，退出码 0，生成新备份。
- **源码核对**：四份记录器相关源码与 1153 一致，`.meta` 与 `BoatPhysics` 未改。
- **Unity 编译**：随后该原工程在 Unity 6000.5.11f1 下编译成功：**0 个错误、61 个警告，未进入 Play**。
- **证据类型**：GUI Console 截图和 Editor.log，不是只有 Console 文字。61 个警告保留在记录中。
- **不能 1:1 对比**：这是当时的 GUI Console 计数，与 2026-12-02 无头编译日志里的 `warning CS*` 行数不是同一证据类型。
- **审阅**：脚本身份与这次执行记录都已审阅，见下方证据索引。

### 隔离工程手动阶段

隔离工程在拷入运行器后编译成功，并有 CS0618 过时 API 警告。该警告不否定编译成功，也尚未作为专门整改关闭。

手动阶段已核验：

- 默认关闭时，Play 前、中、后都没有生成 CSV。
- 打开记录后，新建仅含 33 列表头的会话文件。
- 受控采样写入 5 行合成记录：`input`、`force_request`、`force_before`、`force_after`、`motion_pre_solve`。
- Console 中的文件名 `usv_step_20261125_054432_331_1222fe3a8caa4d9da214e46dc5317407.csv` 与刚体标识已和 CSV 交叉核对。
- 该 CSV 的 SHA256 为 `8abe89287c4e54da0b76434f7ee4c70694c89aeae436a4b5f1b894d69e235820`。

证据类型是 Console 运行日志、截图和 CSV。这次是手动测试，没有自动运行器的 Editor.log。这些行是合成日志，不代表实际 `AddForce`。

### 四次自动计划

- 计划都在 `$ISOLATION_PROJECT`、场景 `Assets/RecorderIsolation/RecorderIsolationTest.unity`、Unity 6000.5.11f1（编辑器修订标识 `5c3a1087d8e4`，不是 SHA256）上执行。
- 单独一个 `ok=true` 或单独一个退出码不作为验收。
- 下列结论来自已审阅的日志、证据 JSON，以及相应 CSV 或终端记录。
- 原始 JSON 不在本页展开。

1. **门禁** `editmode-gates`，run id `emg20261125T105548Z-508032618`。日志开始于 2026-11-25T10:55:48Z（2026-11-25 02:55:48 AM PST（合 2026-11-25 18:55:48 Asia/Shanghai，UTC+8））。门禁达标，且有不进入 Play 的正向记录。证据类型：Editor.log、证据 JSON。
2. **同体去重** `dedup-same-body`，run id `dsb20261125T114205Z-144875576`。日志开始于 2026-11-25T11:42:05Z（2026-11-25 03:42:05 AM PST（合 2026-11-25 19:42:05 Asia/Shanghai（UTC+8）））。同一步对同一刚体两次调用 `RecordMotionPreSolve` 后，CSV 只保留一行 `motion_pre_solve`，`fixedTime` 为 `0.020000`。这是同一步内的记录去重，不是两次物理解算。证据类型：Editor.log、证据 JSON、一份新 CSV。
3. **双体记录** `dedup-two-bodies`，run id `dtb20261125T120126Z-2667013543`。同一 `step=1`、同一时刻，两个不同的 uint64 刚体标识 `568105584918811658` 与 `568105584918811670` 各保留一行，互相不去重。该计划已正常退出 Play 并结束批处理。证据类型：Editor.log、证据 JSON、一份新 CSV。
4. **组件启停** `lifecycle-disable`，run id `lcd20261125T121130Z-1053849`。
   - **日志开始**：2026-11-25T12:11:30Z（2026-11-25 04:11:30 AM PST（合 2026-11-25 20:11:30 Asia/Shanghai（UTC+8）））。
   - **流程**：先打开第一份会话；禁用组件后会话关闭，但保留期望开关与实例指向；禁用期间再请求开启不新建文件；重新启用后换用不同路径的第二份文件；再关闭并退出 Play。
   - **结果**：两份新 CSV 都只有 33 列表头、没有数据行。这是本计划不写入采样的预期结果。
   - **退出码**：终端真实退出码 0 表明这次批处理进程已经返回。
   - **证据类型**：Editor.log、证据 JSON、两份新 CSV，以及终端退出码。

- 正常批处理退出已经证实：`dedup-two-bodies` 已正常退出 Play 并结束批处理
- `lifecycle-disable` 在关闭会话并退出 Play 之后，终端退出码 0，批处理进程已经返回。`editmode-gates` 的结论是门禁达标且不进入 Play。活动会话仍打开时直接退出 Editor、依赖 `OnApplicationQuit` 自动关闭会话的分支没有单独测试。已经证明的正常批处理退出，不代替这个未测分支。

允许的自动计划就是以上四个。这些计划不调用 `AddForce`，也不引入 ROS。没有默认一次跑完全部计划。

### 本轮尚未验收

下列事项不在**记录器隔离验证**当时的结论内。未列入该轮验收，不表示平台其余已确认工作没有实现，也不覆盖或否定其后 2026-11-25 测试场景中的真实施力与运动记录。后者见 [阶段 1 测试场景运动验收](#阶段-1-测试场景运动验收)。

- 真实 `AddForce`、推进器、水动力或船舶动力学
- ROS、训练、实艇
- 活动会话仍打开时直接退出 Editor 的 `OnApplicationQuit` 分支
- Unity 包装测试、跨会话标识稳定性、写盘性能
- 自动计划启动前旧 CSV 未改的独立 inode 证明
- 原工程编译中的 61 个警告，以及隔离运行器中的 CS0618 警告（均未作为专门整改关闭）

### 证据索引

本索引只列已审阅、且适合公开引用的最终身份和文件哈希。SHA256 均写全 64 位。原始日志已审阅，不附带个人路径发布。

- 当前身份（本节，2026-11-25）：生产记录器包 `usv-step-recorder-rev-20261124-1153`
- 在原工程实际执行成功的升级脚本 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py`（1043→1153）
- 隔离驱动包 `usv-recorder-isolation-review-20261124-1317`（其中记录器源码为 1153 原样复制）
- Editor 运行器最终包装 `usv-recorder-editor-runner-review-20261125-0055`。2026-12-02 起，原工程已增量升级到记录器修订版 rev-20261202-1220，见下一节。

| 对象 | SHA256 |
| --- | --- |
| 生产记录器包 `usv-step-recorder-rev-20261124-1153.zip` | `bc2013baabe9eb28c799048d4fb722fecaeef4684f4dd1daa2ce983cb4834640` |
| `UsvMotionRecorder.cs` | `fc7f35018f1b1e15bc9eeb8027d9b5042982538efbbf473e0f9769c907ab0b7e` |
| `UsvMotionRecorder.cs.meta` | `4403ee0412082fa3646b80701934a5e6a0831b3d1a20b67bca1e73a2098ab676` |
| `UsvStepLog.cs` | `b5806710400aa7fb92a194c132a8e38175a31e61066172d3e03cb243a7f8d5c7` |
| `UsvStepLog.cs.meta` | `f51ca0aa78f48f5b443678eeadabd95e6574cde136ef02233dc4e115ece06227` |
| 隔离驱动包 `usv-recorder-isolation-review-20261124-1317.zip` | `a2063821e78cc0525d1febc627d783cfb529ba0c8006cd1a18d2dbf09d2cd393` |
| `UsvRecorderIsolationDriver.cs` | `b499f4e466eacf4cce6d64490a92d750fdf99e9cf77b4e486a301582b3dad67d` |
| `UsvRecorderIsolationDriver.cs.meta` | `04224ce4f6a046a4161afca0e9e838dcbc455a2e5e87646699f1bd5390ded274` |
| 运行器最终包装 `usv-recorder-editor-runner-review-20261125-0055.zip` | `4fb57729c5612d7005acb72e31e9e6c851723d22a615fc9c237f420a1a19e86a` |
| `UsvIsolationEditorRunner.cs` | `894e62d7e70a2c610d672b2f68c8117021b0a81aaa3f6d6b493cea2d7fb8d34d` |
| `UsvIsolationEditorRunner.cs.meta` | `d1ec3645244ae5e1c076b01d6dda8916157d9a38430818de057dee3f762a6aa7` |
| 已在原工程实际执行的升级脚本 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py`（1043→1153） | `8a5a0418dc497d5d0febdc78eb6a023066de0e59bb0061d0a03e50b0c89ff36e` |

隔离驱动包中的记录器源码与上表 1153 的 `UsvMotionRecorder.cs`、`UsvMotionRecorder.cs.meta`、`UsvStepLog.cs`、`UsvStepLog.cs.meta` 哈希一致。

| 计划 | run id | 证据 SHA256 |
| --- | --- | --- |
| `editmode-gates` | `emg20261125T105548Z-508032618` | Editor.log + 证据 JSON（详单见下） |
| `dedup-same-body` | `dsb20261125T114205Z-144875576` | Editor.log + JSON + 新 CSV（详单见下） |
| `dedup-two-bodies` | `dtb20261125T120126Z-2667013543` | Editor.log + JSON + 新 CSV（详单见下） |
| `lifecycle-disable` | `lcd20261125T121130Z-1053849` | Editor.log + JSON + 2 份新 CSV（详单见下） |

**步骤记录器证据 SHA256 表详单**
{: .no_toc }

- **`editmode-gates`**（`emg20261125T105548Z-508032618`）：Editor.log `8c7998009d81bd85c8c48eaae83c9c5fae618ff8dc4500c2c64fbe858bb9471d`；证据 JSON `7a4061f65e2c6be00e17e784e8643fb8123cac159acd21ab7ff5baa7a16fc3ad`。
- **`dedup-same-body`**（`dsb20261125T114205Z-144875576`）：Editor.log `015815532c62cd1353976cb26da315d9584bb238e64e65d30239787e20c1c179`；证据 JSON `a81d38f80566630d3946b93404f19c253d02d6d77e566119ded0f32656c95b4e`；新 CSV `7909cf9eb81da9acd37ce2e1a23bd27fcd554aa04b7d683d076e72295a133175`。
- **`dedup-two-bodies`**（`dtb20261125T120126Z-2667013543`）：Editor.log `55e6c1ef129a6d52d4e3f51532618531ba6e806f6741672cda6df63f8d90ee47`；证据 JSON `43b75dfd3aa1a2a42cb518017a84c1c4f3d6ea33b6a7eb71be9815ee7b0624d6`；新 CSV `3bcada39385abca32f90678533a70f09ab5108235beca9aa47b68cbc7b633d66`。
- **`lifecycle-disable`**（`lcd20261125T121130Z-1053849`）：Editor.log `4c88329a7e25eb89cdbcda9566a1146ce34a7572e4db7c3889233504914f6361`；证据 JSON `940a5a9631e6884dc30764dff216f32b09a411f0334f123d3c4a8bc87ad3de65`；两份新 CSV 的内容哈希同为 `037e3640138b35e8cfbf1ccc27e8f96d7c6808f145df1748ae3570fb393c232a`（文本相同，不是同一文件）。

---

## 记录器修订版 rev-20261202-1220 {#记录器修订版-rev-20261202-1220}

整理日期：2026-12-02，时区 Asia/Shanghai（CST，UTC+8）。下列数字与哈希均为当天在本机 Ubuntu 24.04、Unity 6000.5.11f1（编辑器修订标识 `5c3a1087d8e4`，不是 SHA256）上的**本机实测**，不是打开本页时的实时复查。

路径只用占位符：

- `$MARUS_EXAMPLE`（默认 `$HOME/usv-projects/marus2-example`）
- `$ROS2_WS`（默认 `$HOME/marus2_ws`）
- `$RECORDS`（`$HOME/.config/unity3d/LABUST/marus2-example/usv-records`）。

### 命名区分（请先读这一段）

- 历史文档里出现过「脚本 1220」或「升级脚本 1220」。
- 那是 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py`，作用是把记录器从 1043 应用到 **1153**，对应生产包 `usv-step-recorder-rev-20261124-1153`。
- 它**不是**本节的记录器修订版。

- 本节记录的是记录器修订版 **rev-20261202-1220**，生产包为 `usv-step-recorder-rev-20261202-1220`，升级脚本为 `apply_usv_upgrade_1153_to_1220_rev20261202.py`（1153→1220）
- 下文一律写全名加修订号，不再使用可能混淆的简称「脚本 1220」。

### 测了什么、没测什么

本轮验收了四件事：

- 修订版的纯 C# 检查；
- 在原示例工程上只增量替换 3 个 Runtime 源文件；
- Unity 无头编译为零报错；
- 在既有测试场景里做一次 Play + ROS2 实采，核应对消除的启动空 `corrId` 施力行，以及 0.20 s 保持窗到期时写出的 `force_hold_expired` 事件。

本轮**没有**把这件事写成：

- 动力学精度已通过，或完整推进曲线 *C*(*u*) 已验收
- 许可证已通过，或可无条件再分发
- 记录器全部问题都已关闭
- 长时训练、多次复现试验，或其他场景 / 官方 `ExampleScene` / 实艇上的核验
- 重跑 2026-11-30 的原离线对照脚本，或把当时的 `RESULT FAIL_STAGE2_INPUTS` 改写成「已被强制通过」
- 阻尼辨识；此前另整理的动力学精度对照报告仍只在本地暂存，未纳入本页

### 修订范围

- 生产包 `usv-step-recorder-rev-20261202-1220.zip` 为 145569 字节，SHA256 `fdfce72f3e37ec6d622e993dbb7e36fa83eb2ca2932500555f0f3708675e814b`。
- 相对 1153，只改了 3 个 Runtime 源文件：

| 对象 | SHA256（修订版 rev-20261202-1220） | 1153 对照（取自该修订包清单，不是估写） |
| --- | --- | --- |
| `Thruster.cs` | `ae96cfdc645678e6b0aae6ffeb84c1c75090a72d8b1875e5d2af7ea457499f55` | `7e9d23a540f9dbd1fc067695014e8c68b9717dd143f01bee8e2014ccdac44945` |
| `UsvMotionRecorder.cs` | `a5df6f050374c8d26ba83a08caa8830ff9da063055fadf9ddd12de75175368c5` | `fc7f35018f1b1e15bc9eeb8027d9b5042982538efbbf473e0f9769c907ab0b7e` |
| `UsvStepLog.cs` | `9f9b8e394530779cc4d744881d3d1ecbe3ea00436c71d00ac4c218a1e04b123b` | `b5806710400aa7fb92a194c132a8e38175a31e61066172d3e03cb243a7f8d5c7` |

下列项保持原样，本轮没有改写官方约定或 1153 已落地的接口选择：

- 官方 `TimeSinceForceRequest` 初值仍为 `0.0f`，保持窗仍为 `<= 0.2f`
- `AddForceAtPosition` 的调用顺序未改
- `BoatPhysics.cs` 仍是 1153 的钩子副本，`ThrusterController.cs` 未改
- 全部 6 个相关 `.meta` 的 GUID 未改
- 仍使用 `EntityId` / `ulong`
- 冻结的 33 列表头未改

- 新事件复用已有列 `recordType` / `phase`，取值为 `force_hold_expired` / `hold_expired_stop_apply`。它在某个推进器的保持状态从「仍在保持」变为「已经到期」时写一次，且该推进器当时有非空 `corrId`
- 行内携带到期前最后保持的 `forceReq_N`，**不得**把这条事件当成显式三零。

33 列表头（与 1153 冻结表头一致）为：

```
eventSeq,step,fixedTime_s,recordType,phase,corrId,pairId,thrusterIndex,thrusterInstanceId,rbInstanceId,inputValue,forceReq_N,forceX_N,forceY_N,forceZ_N,forcePosX_m,forcePosY_m,forcePosZ_m,frame,unit,posX_m,posY_m,posZ_m,rotX,rotY,rotZ,rotW,velX_m_s,velY_m_s,velZ_m_s,angVelX_rad_s,angVelY_rad_s,angVelZ_rad_s
```

### 四道验收

#### 1. Ubuntu Mono 纯 C# 检查

508 项检查全部通过，`OBSERVED_EXIT_CODE=0`。测试文件里有 2 条无害的 CS0219 警告，已记录，不构成失败。508 与此前 1153 的 196、1043 的 162 分属不同修订版，不能互相替代。

#### 2. 原工程三文件增量应用

- 在本机 `$MARUS_EXAMPLE` 执行升级脚本 `apply_usv_upgrade_1153_to_1220_rev20261202.py`（31798 字节，SHA256 `751315680230162c736b500023d81b33e5266296f17b6811e739786bd8d2ff34`）。结果为 `RESULT=SUCCESS`，`OBSERVED_EXIT_CODE=0`。工程外备份在 `$HOME/usv-patch-backups/marus2-core-from-1153-to-1220-20261202_131311-25e2ca`。8 个见证文件（`ThrusterController.cs`、1153 钩子副本 `BoatPhysics.cs`，以及全部 6 个相关 `.meta`）应用前后逐字节不变
- 工程内没有 `.rej` / `.orig` 残留。

另有 172 项合成套件在准备该脚本的环境中全部通过。那是合成目录上的测试，**不是**这次在用户 Ubuntu 工程上的正式应用本身。

#### 3. Unity 无头编译

- 使用 Unity 6000.5.11f1，参数为 `-batchmode -nographics -quit`，退出码 0。
- 日志记录了一次真实脚本编译（`AssetDatabase: script compilation time: 4.087416s`）
- `error CS*` 为 0。
- 本轮 3 个修订版 rev-20261202-1220 源文件为 0 个警告。
- 同一份日志里共有 50 行来自 MARUS 原有模块的既有 `warning CS*`。

完整日志在工程外：`$HOME/usv-patch-backups/unity-compile-check-1220-mFIIvFkK/Editor.log`（1027 行，119620 字节）。

请把两类警告计数分开读：1153 时期在 GUI Console 记下的是「0 个错误、61 个警告」；本次是无头模式 Editor.log 里的 `warning CS*` 行数 50。证据类型不同，**不能 1:1 对比**，也不能据此写成警告已经减少或增多。该次编译检查未进入 Play，也未保存场景。

#### 4. 一次 Play + ROS2 实采

- 场景仍是 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`，SHA256 `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`。
- 会话结束后该哈希仍与基线逐字节一致，场景没有被保存。

{: .important }
该测试场景里，`UsvMotionRecorder` 的 `Recording` 复选框默认是关闭的（序列化为 `recording: 0`）。若进入 Play 前不在 Inspector 中勾选，就不会生成新的 CSV。勾选后不要保存场景，以免把默认开关写进场景文件。退出 Play 时如出现保存提示，选择不保存。

本次实采的操作顺序（本机实测记录，不是新的试验授权）为：

1. 在 `$ROS2_WS` 启动适配器，不设置 `ROS_DOMAIN_ID`：
   `ros2 launch marus2_ros_adapter ros2_server_launch.py server_ip:=127.0.0.1 server_port:=30052`
   ```
   timeout -s INT 2 ros2 topic pub -r 10 --wait-matching-subscriptions 1 --max-wait-time-secs 10 --qos-reliability reliable --qos-durability volatile /marus_boat/pwm_out std_msgs/msg/Float32MultiArray '{data: [0.12, 0.12, 0.0]}'
   ```
   ros2 topic pub --once --wait-matching-subscriptions 1 --max-wait-time-secs 10 --keep-alive 1 --qos-reliability reliable --qos-durability volatile /marus_boat/pwm_out std_msgs/msg/Float32MultiArray '{data: [0.0, 0.0, 0.0]}'
   ```
3. 发布约 2 秒的小推力后直接停发，再等 2 秒：
   ```
   timeout -s INT 2 ros2 topic pub -r 10 --wait-matching-subscriptions 1 --max-wait-time-secs 10 --qos-reliability reliable --qos-durability volatile /marus_boat/pwm_out std_msgs/msg/Float32MultiArray '{data: [0.12, 0.12, 0.0]}'
   ```
4. 再发布一次显式三零：
   ```
   ros2 topic pub --once --wait-matching-subscriptions 1 --max-wait-time-secs 10 --keep-alive 1 --qos-reliability reliable --qos-durability volatile /marus_boat/pwm_out std_msgs/msg/Float32MultiArray '{data: [0.0, 0.0, 0.0]}'
   ```
5. 退出 Play，不保存场景，然后停止适配器

- 新 CSV 为 `$RECORDS/usv_step_20261202_062345_651_5fd024a805f24f9ebc63e791b7303141.csv`，412108 字节，1708 行数据，SHA256 `9dcd871020b5509df5be17c8d0ac29497bf54dd40abbe65b466342cbe439c50e`。
- 文件名中的 `20261202_062345` 按本站既有约定视为 UTC（合 2026-12-02 14:23:45 Asia/Shanghai）
- 下面的时刻是 CSV 中的 `fixedTime_s`（仿真时间），不是墙钟。

行类计数：`motion_pre_solve` 1138；`input` 与 `force_request` 为 42:42；`force_before` 与 `force_after` 为 240:240；`force_hold_expired` 为 6。33 列表头与上一节冻结表头一致。

- 启动空 `corrId`：第一条 `input` 出现在 `12.720000` s
- 在此之前的 637 行全部是 `motion_pre_solve`。`force_before` / `force_after` / `force_hold_expired` 中空 `corrId` 的行数为 **0**。对照：修订版 1153 在 2026-11-30 的持续施力会话里，每个会话都有 66 条启动阶段空 `corrId` 力行。

保持窗到期事件：

- 最后一条非零推力输入在 `13.880000` s，`corrId` 为 `80b67af54b024504b339f6afaa0969de`
- `14.099990` s 出现 3 条 `force_hold_expired` / `hold_expired_stop_apply`，`forceReq_N` 分别为 `0.000000`、`1.961417`、`1.961417`
- 显式三零输入在 `16.839990` s，`corrId` 为 `23891da3947445a98d6133aa5f082939`
- `17.059990` s 再出现 3 条同类事件，`forceReq_N` 均为 `0.000000`

`1.961417` N 与此前已发布的输入 `0.12` 短脉冲请求推力在 6 位小数上相同，这里只作对照，不另写成新的曲线验收。到期事件携带的是到期前最后保持的请求推力，不得把 `force_hold_expired` 当成显式三零。

### 本项尚未覆盖

- 只做了一次 Play 实采，不是长时训练，也不是重复复现试验
- 未在其他场景、官方 `ExampleScene` 或实艇上核验
- 未重跑 2026-11-30 的原离线对照脚本；当时的 `RESULT FAIL_STAGE2_INPUTS` 仍是那一次的历史记录
- 此前观察到的 CSV 与 CLI 计数差仍待核，本轮不做结论
- 阻尼辨识仍延后；动力学精度对照报告未纳入本页
- 活动会话仍打开时直接退出 Editor 的 `OnApplicationQuit` 分支，仍未单独测试

- 上列「阻尼辨识仍延后」是 2026-12-02 本节写就时的状态，予以保留，以免改写当时的验收边界。2026-12-02 至 2026-12-03 已另做表观纵荡阻尼辨识，见下方入口与专页 [表观纵荡阻尼辨识（rev-20261202-1220）]({% link docs/operations/dynamics-rev-20261202-1220.md %})。
- 该工作仍不设动力学及格线，也不回写 Prefab。
- CSV 与 CLI 计数差仍待核。

阶段 1 总体仍保持进行中。本节不授权新的试验。

### 证据索引

SHA256 均写全 64 位。原始日志已审阅，不附带个人路径发布。

| 对象 | SHA256 或标识 |
| --- | --- |
| 生产记录器包 `usv-step-recorder-rev-20261202-1220.zip`（145569 字节） | `fdfce72f3e37ec6d622e993dbb7e36fa83eb2ca2932500555f0f3708675e814b` |
| 升级脚本 `apply_usv_upgrade_1153_to_1220_rev20261202.py`（31798 字节） | `751315680230162c736b500023d81b33e5266296f17b6811e739786bd8d2ff34` |
| `Thruster.cs` | `ae96cfdc645678e6b0aae6ffeb84c1c75090a72d8b1875e5d2af7ea457499f55` |
| `UsvMotionRecorder.cs` | `a5df6f050374c8d26ba83a08caa8830ff9da063055fadf9ddd12de75175368c5` |
| `UsvStepLog.cs` | `9f9b8e394530779cc4d744881d3d1ecbe3ea00436c71d00ac4c218a1e04b123b` |
| 测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`（会话前后一致） | `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a` |
| 实采 CSV `usv_step_20261202_062345_651_5fd024a805f24f9ebc63e791b7303141.csv`（412108 字节，1708 行数据） | `9dcd871020b5509df5be17c8d0ac29497bf54dd40abbe65b466342cbe439c50e` |
| 无头编译日志 | `$HOME/usv-patch-backups/unity-compile-check-1220-mFIIvFkK/Editor.log`（1027 行，119620 字节） |
| 工程外备份目录 | `$HOME/usv-patch-backups/marus2-core-from-1153-to-1220-20261202_131311-25e2ca` |

- 未改文件的 1153 对照哈希见上一节证据索引，以及修订包清单中的 `ThrusterController.cs` `51fe7d4763b1d9878768fafe17ea4c2d13337b65e8c3a3eed2dd9f1973fe4615`、1153 钩子副本 `BoatPhysics.cs` `e4aad7ce765149a03cc76c03ada50a7fddb789c1f2a512791f5f1fb201694653`
- 相关 `.meta` 与上一节已公布值一致。

## 表观纵荡阻尼辨识（rev-20261202-1220） {#表观纵荡阻尼辨识rev-20261202-1220}

本节是入口摘要。冻结哈希、CSV 文件名与完整 SHA256、窗口切分、系数、交叉验证、12 格敏感性、两项机理诊断与配图，以专页为准：

[表观纵荡阻尼辨识（rev-20261202-1220）]({% link docs/operations/dynamics-rev-20261202-1220.md %})

- 2026-12-02 至 2026-12-03，在同一测试场景 `ExampleScene_Stage1MotionAcceptance.unity`（不是官方 `ExampleScene.unity`）与记录器修订版 `rev-20261202-1220` 上，完成了阶段 A 冻结、阶段 B 首轮纵荡套件（`B0`、`B1-0.12`、`B1-0.24`、`B1-0.48`、`B2`、`B3` 及错类型空跑保留件）、因过渡窗过长而触发的前向定向补采、可选倒车 `B3` 补采（记录门禁达标，主口径 `n_clean_coast = 0`），以及阶段 C 离线重算。
- 【本机实测】

- **正式联合干净衰减样本**：定向补采后，为 `B1-0.24` 补采 27 点 + `B1-0.48` 补采 109 点，合计 136 点。
- **表观系数**：线性+二次 \(\alpha_1=0.687653\)、\(\alpha_2=0.477850\)、\(c_1=206.2959\,\mathrm{kg/s}\)、\(c_2=143.3551\,\mathrm{kg/m}\)（\(m=300\,\mathrm{kg}\)）。
- **正式双向交叉验证**：
  - `B1-0.24→B1-0.48` 为外推，RMSE `0.000235 m/s`、R² `0.999874`；
  - `B1-0.48→B1-0.24` 为内插，RMSE `0.000020 m/s`、R² `0.999939`。
- **标注**：（本机已测数值；系数本身仍标未验证）【本机实测】【未验证】

- `QC_RECORD_ONLY` 只是记录门禁，**不设动力学及格线**，**不回写 Prefab**，`T200` / `forceReq_N` 保持 **license-pending**。
- 差动 `B4` 仍暂缓。
- 可选倒车 `B3` 补采已执行并收尾（记录门禁达标，主口径 `n_clean_coast = 0`，不纳入正式干净衰减样本）
- 不把 Target A 报告或 GNSS 脱敏等未合并事项写入本节。

{: .important }
阶段 1 总体仍保持进行中。本节不授权新的试验，也不把表观阻尼写成已验收通过。

## Stage-1C A-Hold · A3-R8-S6 三轮对照（R1/R2/R3） {#stage1c-a-hold-a3r8-s6-三轮对照}

本节是入口摘要。完整数字、三种间隙区分、预登记口径与证据哈希，以专页为准：

[Stage-1C A-Hold · A3-R8-S6 三轮对照（R1/R2/R3）]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %})

- 2026-12-07 在同一 S6 测量配置下完成 R3，并与 R1/R2 离线对照。R3 保持窗 11:44:54.887–11:44:59.894 CST（UTC+8），窗长 5.007 s，`hold_end`，窗内 max `recv_gap` 0.130696 s（未 trip）
- thr 0.05 为 18/18 not_blocked。【本机实测】+【盒上核对】

按预登记口径只写：三次独立观察一致，迟到时互斥组基本空着，H7 作主因持续被削弱，N=3 仍弱；越线与否像门限附近自然波动，三轮仍不足以定规律。本节对应的专页是验证摘要草稿，已于 2026-12-07 随 PR #15 发布；发布不是动力学 PASS，门禁未放宽。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-07，Asia/Shanghai（UTC+8）<br>
· **时区标注**：见各专节。<br>
· **交接基线**：历史验证记录、公式与历史数值仍为 2026-11-24 交接基线，未改写原记录值。<br>
· **保持已发布正文与旧锚点**：阶段 1 测试场景运动验收全文、GNSS 三项结论、推进转向离散短脉冲、IMU / LiDAR 与 TF 树核验及方案 A、开源许可证审计。<br>
· **2026-11-30**：对称持续施力对照专节保持为当时的描述性对照，并补记指向 2026-12-02 修订版的交叉引用，不改写原第 2 段失败即停结论。<br>
· **记录器局部验证**：历史结论保持原样，仅把当时的升级脚本写全名，以免与修订版 rev-20261202-1220 混淆。<br>
· **2026-12-02**：记录器修订版专节保持原验收正文，仅在「本项尚未覆盖」末尾加历史状态说明。<br>
· **2026-12-03**：增补表观纵荡阻尼辨识入口专节并指向独立页面。<br>
· **2026-12-07**：再增补 Stage-1C A-Hold A3-R8-S6 三轮对照入口专节并指向独立页面。<br>
· **状态**：已发布（2026-12-07，PR #15）。不是动力学 / 完整曲线 / 许可证通过，也不回写 Prefab，也不表示记录器全部问题已关闭。
