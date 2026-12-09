---
title: 源码与状态限定
parent: 问题与记录
nav_order: 2
last_modified_date: 2026-12-02
---

# 源码与状态限定
{: .no_toc }

本页记录源码范围、工作区状态的限定说明。**不能概括为整个工程干净**。

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 源码与工作区状态限定说明

| 项 | 内容 |
| --- | --- |
| 已确认（历史） | 清理诊断代码后，仅 `Thruster.cs`、`ThrusterController.cs`、`AUVRosController.cs` 相对 HEAD 无差异 |
| 不得概括为干净 | 仍有未跟踪的备份文件；主工程此前存在图片暂存差异 |
| 场景 | 当时场景显示未保存，且说明未写入磁盘。当前原 `ExampleScene` 是否仍有未保存标记，本次未再核对 |
| 许可证 | 2026-12-09 用户选定方案 C「分项裁定 + 内部使用」，**不是**许可证已通过（[详见下方](#detail-cs-license)） |

**「许可证」详单**
{: .no_toc #detail-cs-license }

以下为上表「许可证」格原文，按原有分段拆成分条；原文未改，表格对应格只保留一行短结论。

- 旧运行说明中把相关仓库统一写成同一许可证的概括已收回，不再沿用。
- 2026-11-29 已完成只读盘点与三类分类（`ERRCOUNT=0`，`WARNCOUNT=1`），**不是**许可证已通过。
- 官方模块根 LICENSE 多为同一份 Apache-2.0，`uuv_sensor_msgs` 为 BSD。
- `marus2-proto` 与部分资产 / 嵌入文件仍有缺口，Unity / HDRP 受引擎许可约束。
- 详见 [已有验证结果 §开源许可证审计]({% link docs/operations/verification.md %}#开源许可证审计)。

**2026-12-09 裁定**

- **裁定**：方案 C「分项裁定 + 内部使用」【用户确认】。
- **Apache-2.0 官方模块**：可借用、可改造；须保留许可证与版权声明，修改过的文件写明改动。
- **缺口项**：仅内部科研使用，不对外分发；对外发布前逐项补授权或替换。
- **询问邮件**：草稿已备、暂不发送【用户确认】。
- **边界**：仍**不是**许可证已通过，也**不是**可无条件再分发；不是法律意见。
- 详见 [已有验证结果 §许可证裁定（2026-12-09）]({% link docs/operations/verification.md %}#license-decision-20261209)。

{: .note }
新问题或状态变化时应同步更新本页，并关联具体日志或提交；不要在没有新证据时改写归因。

**2026-11-29 许可证第 0 段还看到**：

- 5 个航标 JPG 与 `island_terrain.asset` 相对 HEAD 有差异；
- `marus2-core` 有记录器补丁造成的工作区改动；
- 未跟踪的测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`。

这些只作工作区边界记录，**不是**许可证结论，也不改写上一行「不得概括为整个工程干净」的历史限定。

## 记录器升级与隔离边界

2026-11-25 已审阅的记录器工作与上一节历史限定同时成立，范围不同。

- **1043→1153 升级**：原示例工程早期已经备份，并由升级脚本 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py` 从记录器 1043 应用到 1153。
  - 该脚本不是其后的记录器修订版 rev-20261202-1220。
  - 四份记录器相关源码与当时的 1153 一致，`.meta` 与 `BoatPhysics` 未改。
  - 随后在 Unity 6000.5.11f1 编译为 0 个错误、61 个警告，未进入 Play。
  - 这是当时的 GUI Console 计数，与 2026-12-02 无头编译日志里的 `warning CS*` 行数不是同一证据类型，不能 1:1 对比。
- **隔离测试**：后期隔离测试在独立工程进行，不触碰原工程已有的未保存场景。
- **不标成干净**：这次升级不把整个工程标成干净，也不改写「清理诊断代码后仅 `Thruster.cs`、`ThrusterController.cs`、`AUVRosController.cs` 相对当时 HEAD 无差异」的历史限定。
  - 本次文档没有重新 diff 当前工作区。
  - 当前原场景是否仍未保存，也未再核对。

计数、计划标识和完整 SHA256 见 [已有验证结果 §记录器局部验证]({% link docs/operations/verification.md %}#记录器局部验证)。

**2026-12-02 修订版升级**：已在同一原示例工程，由升级脚本 `apply_usv_upgrade_1153_to_1220_rev20261202.py` 把记录器从 1153 增量升级为修订版 rev-20261202-1220。

- **替换文件**：只替换 `Thruster.cs`、`UsvMotionRecorder.cs`、`UsvStepLog.cs` 这 3 个 Runtime 源文件。
- **见证文件**：`ThrusterController.cs`、1153 钩子副本 `BoatPhysics.cs` 与全部 6 个相关 `.meta`，应用前后逐字节不变。
- **工程外备份**：`$HOME/usv-patch-backups/marus2-core-from-1153-to-1220-20261202_131311-25e2ca`。
- **边界**：这次升级仍然不把整个工程标成干净，也不改写上面的历史限定。
- **详见**：完整哈希、四道验收与边界见 [已有验证结果 §记录器修订版 rev-20261202-1220]({% link docs/operations/verification.md %}#记录器修订版-rev-20261202-1220)。

## 测试场景与原场景边界

2026-11-25 阶段 1 运动验收使用了独立测试场景 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`。该文件由 `ExampleScene` **另存（Saved As）** 得到。

- 原 `ExampleScene` **没有**被这次验收覆盖保存，不能把本次结果读成主示例场景已经改写。
- 只在上述测试场景中关闭了 `marus_boat` 上的 `ASV Primitive Controller`，并且该关闭已随测试场景保存。这是为了让 ROS 推进路径与本地键盘的非物理 `Transform` 路径分开。
- **没有**对 Prefab 执行 Apply。因此该禁用只作用于测试场景中的该实例，不应理解为工程里的 Prefab 资产已被改成默认关闭。
- 上述限定是这次验收的场景边界，不改写上一节「原 `ExampleScene` 当时是否未保存」的历史记录。本次整理也没有重新打开编辑器核对原场景的当前脏标记。

### 其后复用同一测试场景的会话

下列会话都复用了上面的测试场景，均**不能**读成主示例场景或 Prefab 已被改写。

- **2026-11-25 GNSS / GPS 核验**（同日稍后）：
  - 进入 Play 前确认 `ASV Primitive Controller` 仍关闭；
  - 会话中不发推力、不对 Prefab 执行 Apply；
  - 退出 Play 时不保存场景。
- **2026-11-25 推进与转向**（同日晚间，三次会话）：
  - 发送了离散短脉冲与显式三零；
  - 同样未覆盖保存原 `ExampleScene`，未对 Prefab 执行 Apply，也没有按 WASD。

- **2026-11-26 至 2026-11-27 IMU / LiDAR 与 TF 树核验**：
  - **第 0 段**：只读锁定核验确认测试场景仍只额外关闭 `ASV Primitive Controller`。
    - 官方 `marus_boat.prefab` SHA256 为 `e6c360556aa27b0db5aa16b2189f02407840d0b9542a8404e833065828ae56b7`；
    - 测试场景 SHA256 为 `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`。
  - **第 1、2 段**：无推力、不开 Recording、不保存场景、不对 Prefab 执行 Apply。
  - **方案 A**：仅在该测试场景的 `marus_boat` 根实例上临时挂载 `TfStreamerGrpc`，退出 Play 时不保存，也不对 Prefab 执行 Apply。
  - **收尾**：上述两个 SHA256 与第 0 段逐字节一致。因此方案 A 不能读成已保存测试场景或官方 Prefab 已被改写。

- **2026-11-30 对称持续施力**（三次 Play）：
  - 发送了持续对称指令与（除会话 B 外）显式三零；
  - 同样未覆盖保存原 `ExampleScene`，未对 Prefab 执行 Apply，退出 Play 时不保存；
  - 第 0 段只读核验的测试场景与官方 Prefab SHA256 与上文相同；
  - 第 0 段 `WARNCOUNT=2` 记录了 example 工作树脏与 core 中 1153 记录钩子脏，只记录、不自动改；
  - 也**不**把这一点写成当时已把记录器修好，更不授权在当时的持续施力包里重开钩子整改；
  - 钩子的增量升级是 2026-12-02 另行批准并完成的，见上一节。

- **2026-12-02 记录器修订版实采**：
  - 进入 Play 前在 Inspector 勾选了 `Recording`（该场景默认 `recording: 0`）；
  - 退出 Play 时不保存场景，未覆盖保存原 `ExampleScene`，未对 Prefab 执行 Apply；
  - 会话结束后，测试场景 SHA256 仍为 `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`，与第 0 段基线逐字节一致。

**证据入口**：

- 运动记录、CSV 与显式归零证据：[已有验证结果 §阶段 1 测试场景运动验收]({% link docs/operations/verification.md %}#阶段-1-测试场景运动验收)
- 同日晚间的推进与转向离散短脉冲：[已有验证结果 §推进与转向闭环核验]({% link docs/operations/verification.md %}#推进与转向闭环核验)
- GNSS 三项结论：[已有验证结果 §GNSS / GPS 精度、发布频率与坐标系约定]({% link docs/operations/verification.md %}#gnss-gps-约定核验)
- IMU / LiDAR 与 TF 树核验及方案 A 收尾哈希：[已有验证结果 §IMU / LiDAR 与 TF 树核验]({% link docs/operations/verification.md %}#imu-lidar-tf-树核验)
- 对称持续施力对照：[已有验证结果 §对称持续施力对照]({% link docs/operations/verification.md %}#对称持续施力对照)

{: .note-title }
> 内容来源
>
> - **迁移**：迁移自原 `known-issues.md` §源码与工作区状态限定说明。
> - **2026-11-25**：增补记录器升级与隔离边界；测试场景与原场景边界为同日运动验收补记，并补记同日 GNSS 与推进会话均未保存、未 Apply Prefab。
> - **2026-11-26 至 2026-11-27**：再补记 IMU / LiDAR / TF 会话与方案 A 均未保存、未 Apply，且收尾 SHA256 与第 0 段一致。
> - **2026-11-29**：再补记许可证只读盘点所见到的工作区边界，不改历史限定。
> - **2026-11-30**：再补记对称持续施力三次会话均未保存、未 Apply，且第 0 段脏标记只记录、不自动改。
> - **2026-12-02**：再补记记录器修订版 rev-20261202-1220 的增量应用与实采均未保存场景、未 Apply Prefab，并把历史「脚本 1220」写全名为 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py`。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-02<br>
· **交接记录**：历史三文件限定仍为交接记录。<br>
· **保持已发布正文**：记录器由 `apply_usv_upgrade_1043_to_1153_rev20261124_1220.py` 从 1043 应用到 1153 的隔离边界、测试场景另存与 Prefab 未 Apply，仅把当时脚本写全名；2026-11-29 许可证工作区边界。<br>
· **2026-11-30**：补记对称持续施力会话未保存、未 Apply，以及第 0 段 `WARNCOUNT=2` 只记录脏标记。<br>
· **2026-12-02**：补记修订版 rev-20261202-1220 的增量应用与未保存实采。<br>
· **状态**：已发布（2026-12-02，PR #13）。不是动力学 / 完整曲线 / 许可证通过，也不表示记录器全部问题已关闭。
