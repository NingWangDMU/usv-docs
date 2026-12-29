---
title: 第一阶段结论与遗留清单
parent: 项目与架构
nav_order: 3
last_modified_date: 2026-12-09
description: 阶段 1 结论汇总页：已完成项、推迟项、已知现象与遗留、边界，以及进入阶段 2 的方案建议；只汇总既有页面，不新增结论
---

# 第一阶段结论与遗留清单
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .warning }
> **本页性质**：结论汇总页，只汇总本站既有页面已经写明的内容，**不新增试验，也不新增结论**。
>
> - 每条结论都链到详细来源，数字、哈希与边界以来源页为准。
> - 不是打开页面时的实时复查。

## 一行结论 {#stage1-summary}

**第一阶段阶段性收尾（结论汇总），但不标成整体关闭**：

- **已记录**：原版最小闭环已有多项本机实测记录；2026-12-08 工程副本「持久化完整 TF 树」验收通过【本机实测】；2026-12-09 用户裁定许可证方案 C「分项裁定 + 内部使用」【用户确认】。
- **未通过 / 未关闭**：动力学精度、完整推进曲线、传感器标定 / 精度、许可证缺口。
- **状态口径**：路线图阶段表中阶段 1 标「阶段性收尾（遗留转出）」，本页不改该状态。详见 [阶段路线与进度 §开发阶段]({% link docs/architecture/roadmap.md %}#开发阶段)。

---

## 已完成（以各来源页原话为准） {#stage1-done}

| 项目 | 结论（短） | 详见 |
| --- | --- | --- |
| 环境锁定 | Ubuntu 24.04、Unity Editor 6000.5.11f1、HDRP 17.5.0、ROS 2 Jazzy、适配器已锁定【本机实测】 | [环境与工程锁定 §锁定版本]({% link docs/operations/environment.md %}#锁定版本) |
| 示例场景与连接 | 场景可加载；连接与 GPS 消息有历史验证；测试场景为另存，原 `ExampleScene` 未覆盖保存 | [阶段路线与进度 §开发阶段]({% link docs/architecture/roadmap.md %}#开发阶段) |
| 测试场景运动 | 速度 / 位移、离散短脉冲、对称持续施力窗已记录【本机实测】；精度未评价 | [已有验证结果 §已有验证记录]({% link docs/operations/verification.md %}#已有验证记录) |
| GNSS 三项结论 | 频率与设定不一致、坐标系约定已部分核对、数值正确性无法核验【本机实测】 | [已有验证结果 §GNSS]({% link docs/operations/verification.md %}#gnss-gps-约定核验) |
| IMU / LiDAR / TF 静止核验 | 默认 `/tf` 仅 3 条传感器边；方案 A 仅为临时验证【本机实测】 | [已有验证结果 §IMU / LiDAR 与 TF 树核验]({% link docs/operations/verification.md %}#imu-lidar-tf-树核验) |
| 工程副本持久化完整 TF 树 | 2026-12-08 验收通过【本机实测】；官方 Prefab 与官方场景未改动 | [已有验证结果 §持久化完整 TF 树验收（工程副本）]({% link docs/operations/verification.md %}#持久化完整-tf-树验收工程副本) |
| 记录器修订版 rev-20261202-1220 | 2026-12-02 本机四道验收通过；范围有边界 | [已有验证结果 §记录器修订版]({% link docs/operations/verification.md %}#记录器修订版-rev-20261202-1220) |
| 表观纵荡阻尼辨识 | 正式干净衰减 136 点与双向交叉验证已整理；记录门禁，不是动力学及格 | [表观纵荡阻尼辨识专页]({% link docs/operations/dynamics-rev-20261202-1220.md %}#验证边界与后续待定项) |
| Stage-1C A-Hold · S6 三轮 | 2026-12-07 三轮对照已记录；验证摘要草稿，不是动力学 PASS | [S6 三轮对照 §三轮对照表]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %}#4-三轮对照表) |
| 许可证裁定 | 2026-12-09 方案 C「分项裁定 + 内部使用」【用户确认】；不是许可证通过 | [已有验证结果 §许可证裁定（2026-12-09）]({% link docs/operations/verification.md %}#license-decision-20261209) |

**表下详单**
{: .no_toc }

- **环境锁定**（完整提交见环境页）：
  - 示例工程：`0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06`；
  - `marus2_ros_adapter`（适配器源码仓库的记录提交）：`7af7a0b492bb8c55948a2c839a9f077b7cfe4173`；
  - HDRP `17.5.0` 来自 2026-11-29 许可证盘点中对 `manifest.json` 的核对，见 [已有验证结果 §开源许可证审计]({% link docs/operations/verification.md %}#开源许可证审计)。
- **工程副本持久化完整 TF 树**（2026-12-08，约 19:09–19:16 UTC+8）：
  - **改了什么**：副本 Prefab `Assets/Prefabs/marus_boat_tf_persist.prefab` 与场景副本 `Assets/Scenes/ExampleScene_TfPersistAcceptance.unity`；根 `TfStreamerGrpc` 只加在副本上。
  - **查到什么**：完全退出 Unity Editor 再重开后，`tf2_echo` 仍查到 `map → marus_boat/base_link` 与 `map → marus_boat/lidar_frame`【用户确认】。
  - **官方文件未改**：运行后三个官方文件的 SHA256 均与锁定值一致【本机实测】：
    - `Assets/Prefabs/marus_boat.prefab`：`e6c360556aa27b0db5aa16b2189f02407840d0b9542a8404e833065828ae56b7`；
    - `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity`：`bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`；
    - `Assets/Scenes/ExampleScene.unity`：`b1bc97588fd27cae4280c60bdc8744b3ae22fafca3ecfc069a3e2e244f8c546c`。
  - 没有对官方 Prefab 执行 Apply【用户确认】。详见 [阶段路线与进度 §已完成记录：持久化完整 TF 树（工程副本）]({% link docs/architecture/roadmap.md %}#已完成记录持久化完整-tf-树工程副本)。
- **表观纵荡阻尼辨识**（2026-12-02 至 2026-12-03）：
  - 联合 α₁=0.687653、α₂=0.477850，属未验证的表观结果；
  - `PASS_QC_RECORD_ONLY` 只是记录门禁，不设动力学及格线，不回写 Prefab。
- **许可证裁定方案 C**（2026-12-09 约 18:39 UTC+8 选定）：
  - Apache-2.0 官方模块可借用、可改造，须保留许可证与版权声明，修改过的文件写明改动；
  - `uuv_sensor_msgs` 为 BSD 3-Clause，`CLZF2.cs` 两套条款都要满足；
  - 缺口项仅内部科研使用，不对外分发；对外发布前逐项补授权或替换【用户确认】。

---

## 明确不在第一阶段完成 {#stage1-deferred}

- **推迟项**：完整推进曲线、动力学精度、传感器标定 / 精度。
  - 按 2026-12-07 决定推迟，不在原版上验收【用户确认】；
  - 详见 [阶段路线与进度 §下一步]({% link docs/architecture/roadmap.md %}#下一步)。
- **阶段 2「自有模块接入」**：自有动力学、传感器、控制接口替换。尚未开始，无验收结果。详见 [阶段路线与进度 §开发阶段]({% link docs/architecture/roadmap.md %}#开发阶段)。
- **阶段 3「训练、测试与实艇」**：尚未开始，没有训练、评估、部署与实艇验收。
- **`T200` / `forceReq_N` 许可**：仍未决，不得拿 S6 三轮结果绕过。详见 [S6 三轮对照 §NOTE（简写）]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %}#6-note简写)。
- **GNSS 正式墙钟 `hz`**：仍未补测，补测须另批。详见 [已有验证结果 §GNSS]({% link docs/operations/verification.md %}#gnss-gps-约定核验)。

---

## 已知现象与遗留 {#stage1-open-items}

| 条目 | 状态（短） | 详见 |
| --- | --- | --- |
| 0.20 s PWM 门禁偶发越线 | 暂停：已知现象，规律未定；不是修复，也不是 PASS | [S6 三轮对照 §三轮对照表]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %}#4-三轮对照表) |
| 地形粉色块与 Vulkan 水体缓冲警告 | 待验证，未归因 | [已知问题清单]({% link docs/issues/known-issues.md %}#播放时地形粉色块--vulkan-水体缓冲区警告) |
| `RNG_CS.compute` 缺少 `#pragma kernel` | 待验证；运行影响未确认 | [已知问题清单]({% link docs/issues/known-issues.md %}#rng_cscompute-缺少-pragma-kernel) |
| 官方示例默认 TF 树缺少根边 | 官方默认仍缺根边；工程副本已验收通过 | [已知问题清单]({% link docs/issues/known-issues.md %}#官方示例默认-tf-树缺少根边) |
| GNSS / IMU 频率与设定不一致 | 设定 100 Hz，消息头约 25.000 Hz；原因未拆开 | [已知问题清单]({% link docs/issues/known-issues.md %}#gps-精度频率与坐标约定未验证) |
| 许可证缺口项 | 仅内部科研使用，不对外分发；缺口未关闭 | [已有验证结果 §许可证裁定（2026-12-09）]({% link docs/operations/verification.md %}#license-decision-20261209) |
| CSV 与 CLI 计数差 | 仍待核；需另行批准 | [已有验证结果 §记录器修订版]({% link docs/operations/verification.md %}#detail-ver-recorder-rev1220) |

**表下详单**
{: .no_toc }

- **0.20 s PWM 门禁偶发越线**（2026-12-07，同一 S6 配置下三轮）：
  - R1：未越线，窗内 max `recv_gap` 0.1699 s；
  - R2：越线，`FAIL_STOP`，窗内 0.2126 s；
  - R3：未越线，0.1307 s；
  - 三轮 thr 0.05 迟到分类均为 not_blocked；`recv_ts` 相邻间隙 max ≈0.0503–0.0504 s；
  - 文档口径：「越线与否像门限附近自然波动；三轮仍不足以定规律」；
  - 门禁未放宽；采样开销未验证，不得当根因【方案建议】。
- **渲染与导入类现象**：
  - 粉色地形与 Vulkan 警告在 2026-11-25 多次 Play 中再次出现，Console 错误计数为 0，不阻断进出 Play；
  - 与显卡驱动的关联未确认，也不归因于许可证。
- **官方默认 TF 树**：
  - 默认 `/tf` 仅 `base_link -> gps_frame` / `imu_frame` / `lidar_frame` 三条边；
  - 工程副本持久化验收通过，不改变官方文件仍缺根边这一事实。
- **许可证缺口项范围**：
  - `marus2-proto` 与适配器固定引用的 Python proto；
  - 示例模型与材质、T200 曲线数据、`MathNet.Numerics.dll`；
  - 无许可证头的源文件（如 `RNG_CS.compute`、`ThrusterAsset.cs`）、YetAnotherHttpHandler；
  - 询问 LABUST 的邮件草稿已备、暂不发送【用户确认】；
  - proto：上游 `main` 有 Apache-2.0 `LICENSE`，生成代码的 `csharp`、`python` 分支没有（网页核对）【盒上核对】；是否覆盖生成分支未确认。

---

## 边界 {#stage1-boundaries}

{: .important }
> **以下都不能从本页读出。**
>
> - **不是阶段 1 整体关闭**：路线图仍写阶段 1「进行中」。
> - **不是动力学 PASS**：不是完整曲线通过，也不设动力学及格线。
> - **`RESULT_OK=True` 不是 PASS**：S6 三轮中任何一轮都不是 PASS，也不是修复。
> - **方案 C 不是许可证通过**：不是可无条件再分发，也不是法律意见。
> - **TF 验收只在工程副本**：官方 Prefab 与官方场景没有改动，也没有回写。
> - **表观阻尼系数不回写 Prefab**：也不是官方 `BoatPhysics` 已辨识通过。
> - **传感器未标定**：GNSS / IMU / LiDAR 精度均未验收。

---

## 进入阶段 2 的前提与下一步 {#stage1-next}

{: .note }
本节是【方案建议】【未验证】，**不是**已批准的工作包。路线图仍写「下一工程工作包待定」，新的工程试验须另行批准。详见 [阶段路线与进度 §下一步]({% link docs/architecture/roadmap.md %}#下一步)。

- **前提（已有记录）**：
  - 项目目标是借用并改造这个平台，不是原样使用原版；
  - 缺口项仅内部科研使用，对外发布前逐项补授权或替换【用户确认】；
  - 推迟项不在原版上验收【用户确认】。
- **建议顺序**【方案建议】【未验证】：
  1. **自有工程**：以工程副本为基础派生自有工程，原版（官方 Prefab、官方场景与锁定提交）保持只读。
  2. **先定架构与接口**：先写架构与模块接口文档，对应路线图阶段 2 的交付「接口文档与可替换模块」。
  3. **最小可运行系统**：再做最小可运行系统，逐项接入自有模块。
- **仍须另行批准**：新的推进或转向试验、对称差动 `B4`、激活相机 / 声呐、把根 TF 写回官方场景或官方 Prefab、GNSS 墙钟 `hz` 补测。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-09，Asia/Shanghai（UTC+8）<br>
· **性质**：结论汇总页，只汇总既有页面，不新增试验与结论。<br>
· **汇总来源**：阶段路线与进度、已有验证结果、已知问题清单、环境与工程锁定、表观纵荡阻尼辨识专页、S6 三轮对照专页。<br>
· **状态**：已发布（2026-12-09，PR #21）；不是动力学 / 完整曲线 / 许可证通过，也不表示阶段 1 整体关闭。
