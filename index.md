---
title: 首页
layout: home
nav_order: 1
description: Unity无人艇工程：项目蓝图、可复现验证记录与新手指南
permalink: /
---

# Unity无人艇工程
{: .fs-9 }

建设以Unity3D为核心、贯通仿真建模、算法开发、智能训练、系统测试与实艇验证的一体化平台。
{: .fs-6 .fw-300 }

[从这里开始](#从这里开始){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[查看仓库](https://github.com/NingWangDMU/usv-docs){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## 项目概况

**MARUS 2.0 是当前复用基线**，不是项目的最终目标。现阶段先完成最小闭环复现与接口验证，再逐步接入自有模块。

### 当前阶段

**当前主线（截至 2026-12-26 北京时间，M16 结项后）**：项目主线已在自有工程上推进至 M16「独立场景副本可视化升级」结项【本机实测】【用户确认】。

- 2026-12-25 口径曾记为推进至 M15 结项【盒上核对】。

- **阶段 2 · 自有模块接入**：仿真侧主线 M0–M8 与 M15 扰动注入已落地；M16 独立场景副本可视化升级已结项；实艇侧待扩展。
  - M0、M1、M2 已有既有记录，M3 训练接口冒烟已有记录，见 [M3 记录]({% link docs/operations/m3-stop-point.md %})。
  - M4 至 M8 与 M15 的逐项记录见 [阶段路线与进度]({% link docs/architecture/roadmap.md %}) 与 [运行与验收]({% link docs/operations/operations.md %})。
  - M16 独立场景副本可视化升级已结项，见 [M16 独立场景副本可视化升级记录]({% link docs/operations/m16-visual-upgrade.md %})【本机实测】【用户确认】。
  - 实艇侧扩展尚未展开。
- **阶段 3 · 训练、测试与实艇**：进行中。M9–M15 离线与联机评测已结项；实艇硬件联调等【未验证】。
  - M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。详见 [M15 联机扰动注入与扰动下联机验证记录]({% link docs/operations/m15-online-disturb.md %})。

**阶段 1 · 原版最小闭环（阶段性收尾（遗留转出））**。以下各项已有记录，逐项结论与边界见 [阶段路线与进度]({% link docs/architecture/roadmap.md %})：

- 速度 / 位移已记录
- GNSS 三项结论已记录
- 推进与转向离散短脉冲已记录
- IMU / LiDAR 与 TF 树静止核验已记录
- 开源许可证只读盘点与三类分类已记录（存在明确缺口，不是验收通过）
- 对称持续施力对照已记录
- 记录器修订版 rev-20261202-1220 已完成本机四道验收
- 表观纵荡阻尼辨识已记录正式干净衰减 136 点与双向交叉验证
- 2026-12-07 又记录了 [Stage-1C A-Hold · A3‑R8‑S6 三轮对照（R1/R2/R3）]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %})（验证摘要草稿，不是动力学 PASS）
- 2026-12-08 工程副本「持久化完整 TF 树」验收通过【本机实测】（官方 Prefab 与官方场景未改动）

**边界**：以上都**不是**动力学 / 完整曲线 / 许可证通过，也不表示记录器全部问题已关闭，也不回写 Prefab。

阶段结论、推迟项与遗留清单的汇总见 [第一阶段结论与遗留清单]({% link docs/architecture/stage1-conclusion.md %})。

### 下一步

**当前状态引导（2027-01-02，北京时间（UTC+8））**：M17 实时只读遥测已完成隔离副本与域 47 模拟 `/usv/odom` 测试，保持 `stop_only`【本机实测】。详见 [M17 实时只读遥测接入]({% link docs/operations/m17-real-vessel-offline.md %}#m17-live-odom-readonly) 与 [检查点 ④ 操作清单]({% link docs/operations/m17-real-vessel-offline.md %}#m17-checkpoint4-unity-readonly)。检查点 ④ 前置条件（Unity 不启推力链路能否输出 `/usv/odom`）尚待验证。【未验证】

下一段保留截至 2026-12-29 的阶段状态标题。

**当前状态（截至 2026-12-29 北京时间，M16 结项与 M17 离线验证收口后）**：

- M16「独立场景副本可视化升级」结项完成【本机实测】【用户确认】。详见 [M16 独立场景副本可视化升级记录]({% link docs/operations/m16-visual-upgrade.md %})。
- M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
- M17 离线验证（阶段 A v2 与阶段 A-J1）已在盒上收口【盒上核对】【盒上模拟】，智海一号实艇前置核对清单已定稿。详见 [M17 阶段 A v2 与阶段 A-J1 离线验证汇总]({% link docs/operations/m17-real-vessel-offline.md %})。实艇项全部【未验证】。
- M17 阶段 A-J2（智海二号离线协议与安全参数适配，纯离线 `stop_only`）三步为 57/57、112/112、111/111 ok【盒上核对】，已于 2026-12-29 02:44 北京时间收口封存；智海二号上艇前核对清单已起草。详见 [M17 离线验证汇总 · 阶段 A-J2]({% link docs/operations/m17-real-vessel-offline.md %}#m17-stage-a-j2)。智海二号实艇物理项全部【未验证】。
- M17 阶段 A-J3（多艇统一离线接口与 ROS 2 桥接，纯离线 `stop_only`）三步为 111/111、110/110、176/176 ok【盒上核对】，已于 2026-12-29 21:18:52 北京时间收口封存。详见 [M17 离线验证汇总 · 阶段 A-J3]({% link docs/operations/m17-real-vessel-offline.md %}#m17-stage-a-j3)。真实 ROS 2 Jazzy 挂接与实艇物理项全部【未验证】。
- M5 ILOS v2 离线沙盒与 144 回合全量离线 A/B 对照：到达 `104/144 → 118/144`，安全停机回合 `5 → 0`，结局退化 0【盒上模拟】【盒上核对】。详见 [M15 记录 · M5 ILOS v2]({% link docs/operations/m15-online-disturb.md %}#m15-m5-ilos-v2-offline-ab)。实艇、联机与 `full_135` 现场包仍【未验证】。
- 2026-12-30 北京时间（Asia/Shanghai）：M5 ILOS v2 强横流 Ubuntu 真实 Unity + ROS 2 联机实测（10/10 回合），到达 `1/5 → 5/5`，安全事件 `317 → 0`【本机实测】。详见 [M15 记录 · 6.5 联机实测]({% link docs/operations/m15-online-disturb.md %}#m15-m5-ilos-v2-online-ab)。实艇仍【未验证】。
- 2026-12-30 北京时间（Asia/Shanghai）：M17 阶段 A-J3 Ubuntu 真实 ROS 2 Jazzy rclpy 纯离线回环重跑为 106/106 ok【本机实测】。详见 [M17 离线验证汇总 · 真实 rclpy 回环]({% link docs/operations/m17-real-vessel-offline.md %}#m17-aj3-real-rclpy)。实艇仍【未验证】。
- 2026-12-30 北京时间（Asia/Shanghai）：M17 阶段 A-J4 仿真遥测到 A-J3 多艇 rclpy 纯离线联调，Step 1 单测 21/21 ok【盒上核对】，Step 2 真实 rclpy 联调 26/26 ok【本机实测】。详见 [M17 离线验证汇总 · 阶段 A-J4]({% link docs/operations/m17-real-vessel-offline.md %}#m17-aj4-sim-telemetry)。实艇仍【未验证】。
- 2026-12-31 北京时间（Asia/Shanghai）：主工程 4 个本地 Git 基线已收口（根仓库 `main` 441 个文件 `440/440 ok`，Unity 独立仓库与 2 个子模块 `local/usv-baseline` 210 项 `223/223 ok`），4 个基线均已推送至独立私有仓库，远端提交号与本地一致【本机实测】【盒上核对】。详见 [全工程 Git 本地版本化记录]({% link docs/operations/git-versioning.md %})。
- 2027-01-02 北京时间（Asia/Shanghai，UTC+8）：M17 实时只读遥测接入，双端单测均为 61/61 ok【本机实测】【盒上核对】；Ubuntu 域 47 模拟 `/usv/odom` 的真实 rclpy 端到端测试已完成，保持 `stop_only`【本机实测】。详见 [M17 实时只读遥测接入]({% link docs/operations/m17-real-vessel-offline.md %}#m17-live-odom-readonly)。
- M17 下一步为 Unity Play 实时只读联调，详见 [检查点 ④ 操作清单]({% link docs/operations/m17-real-vessel-offline.md %}#m17-checkpoint4-unity-readonly)【方案建议】【未验证】。检查点 ④ 前置条件（Unity 不启推力链路能否输出 `/usv/odom`）尚待验证。

**2026-12-25 口径（M15 结项后，历史记录）**：

- M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
- 下一里程碑 M16 待立项。
- 主要候选方向【方案建议】：
  - 独立场景副本可视化升级；
  - 强横流与 15 组完整联机评测收口；
  - 或实艇接口联调。
- 以上候选均未立项，不自动批准工程试验。

**阶段 1 原版边界（2026-12-08/09，维持不变）**：

**下一工程工作包待定**（详见 [阶段路线与进度 §下一步]({% link docs/architecture/roadmap.md %}#下一步)）：

- 2026-12-08 工程副本「持久化完整 TF 树」验收已通过【本机实测】，只是一条结论记录，不自动成为下一工作包
- 推进曲线、动力学精度、传感器标定 / 精度按 2026-12-07 决定推迟，不在原版上验收【用户确认】
- 许可证缺口待用户本人裁定
  - 2026-12-09 用户已裁定方案 C「分项裁定 + 内部使用」，缺口项仅内部科研使用，不对外分发【用户确认】；
  - 详见 [已有验证结果 §许可证裁定（2026-12-09）]({% link docs/operations/verification.md %}#license-decision-20261209)。
- 0.20 s PWM 门禁一项暂停：已知现象，规律未定，不是修复，也不是 PASS
- GNSS 正式墙钟 `hz` 仍未补测
- 不自动授权激活相机 / 声呐、把根 TF 写回官方场景或官方 Prefab、对称差动 `B4`、或新的推进、转向与运动态试验
- CSV 与 CLI 计数差仍待核
- 不把许可证、动力学、完整曲线或表观阻尼系数写成已通过，也不回写 Prefab

{: .warning }
> **本站工程结论是已整理的验证记录，不是打开页面时的实时复查。**
>
> 下面按日期列出的记录，都仍**不能写成**：
>
> - 动力学已验证、完整推进曲线已验收；
> - 定位 / GPS 精度已通过；
> - IMU / LiDAR 已标定；
> - 许可证已通过；
> - 记录器全部问题已关闭；
> - 可以把表观系数回写 Prefab。

<details markdown="1">
<summary>按日期展开：各项记录与不能写成的结论</summary>

- **2026-11-25 运动与推进**：
  - 速度与位移已有 2026-11-25 测试场景的本机实测记录；
  - 同日晚间又记录了多档前向、左右单侧、艏侧与对称倒车的离散短脉冲；
  - 仍**不能写成动力学已验证或完整推进曲线已验收**。
- **2026-11-25 GNSS**：
  - 同日 GNSS 核验已记录发布频率、坐标系约定，以及数值正确性无法核验的条件；
  - 仍**不能写成定位已验收或 GPS 精度已通过**。
- **2026-11-26 至 2026-11-27 IMU / LiDAR / TF**：
  - 又记录了静止条件下的 IMU / LiDAR 话题结构、消息头时间戳间隔与默认 `/tf` 边集；
  - 并用方案 A 做了未保存的临时根 TF 验证；
  - 仍**不能写成 IMU / LiDAR 已标定、精度已通过，或官方 Prefab / 已保存测试场景已持久挂载完整 TF 树**。
- **2026-11-29 许可证**：
  - 又记录了开源许可证只读盘点与三类分类；
  - 仍**不能写成许可证已通过，或可无条件再分发**。
- **2026-11-30 对称持续施力**：又记录了约 9.06–9.40 s 的对称持续施力窗口内的请求推力、前向速度与位移。
- **2026-12-02 记录器修订版**：
  - 又记录了记录器修订版 rev-20261202-1220 的本机四道验收；
  - 启动空 `corrId` 施力行已消除，并写入保持窗到期事件 `force_hold_expired`。
- **2026-12-02 至 2026-12-03 表观纵荡阻尼辨识**：
  - 又记录了同一测试场景上的表观纵荡阻尼辨识：定向补采后正式干净衰减 136 点，联合 α₁=0.687653、α₂=0.477850，以及双向交叉验证；
  - 详见 [表观纵荡阻尼辨识（rev‑20261202‑1220）]({% link docs/operations/dynamics-rev-20261202-1220.md %})；
  - 仍**不能写成动力学已验证、完整推进曲线已验收、记录器全部问题已关闭，或可以把表观系数回写 Prefab**。

</details>

---

## 从这里开始

第一次来，建议按这个顺序读：

1. [项目总览]({% link docs/architecture/overview.md %})：项目分类、数据流、术语与推进力单位
2. [阶段路线与进度]({% link docs/architecture/roadmap.md %})：当前阶段、下一步与边界
3. [环境与工程锁定]({% link docs/operations/environment.md %})：版本、锁定 SHA 与目录占位符
4. [可复现操作]({% link docs/operations/procedures.md %})：启动适配器、WASD 控制与已完成的操作记录
5. [已有验证结果]({% link docs/operations/verification.md %})：各项验证的汇总表与专节
6. [已知问题清单]({% link docs/issues/known-issues.md %})：仍未验收或无法核验的事项

两篇专页（表观纵荡阻尼辨识、S6 三轮对照）是验证结果的详细展开，按需阅读即可。

---

## 快速导航

<div class="code-example" markdown="1">

### 📐 项目与架构
- [项目总览]({% link docs/architecture/overview.md %}) - 项目分类、数据流、推进力单位与施力关系
- [阶段路线与进度]({% link docs/architecture/roadmap.md %}) - 开发阶段、验收要点、历史验证、本机实测证据、许可证只读分类、对称持续施力对照、记录器修订版 rev-20261202-1220 与表观纵荡阻尼辨识
- [第一阶段结论与遗留清单]({% link docs/architecture/stage1-conclusion.md %}) - 阶段 1 结论汇总、推迟项、已知现象与遗留、边界，以及进入阶段 2 的方案建议（汇总页，不新增结论）

### ⚙️ 运行与验收
- [环境与工程锁定]({% link docs/operations/environment.md %}) - Unity 6000.5.11f1、ROS2 Jazzy、锁定SHA
- [可复现操作]({% link docs/operations/procedures.md %}) - 启动适配器、WASD控制、测试场景运动、GNSS、推进短脉冲、IMU / LiDAR / TF 与对称持续施力对照的已完成记录
- [已有验证结果]({% link docs/operations/verification.md %}) - 历史验证记录、单位换算、测试场景运动验收、GNSS 三项结论、推进与转向离散短脉冲、IMU / LiDAR 与 TF 树核验、开源许可证审计、对称持续施力对照、记录器修订版 rev-20261202-1220、表观纵荡阻尼辨识入口、S6 三轮对照入口
- [表观纵荡阻尼辨识（rev‑20261202‑1220）]({% link docs/operations/dynamics-rev-20261202-1220.md %}) - 阶段 A 冻结、阶段 B 首轮纵荡套件、定向补采与阶段 C 离线重算（记录门禁与表观系数，不是动力学及格）
- [Stage-1C A-Hold · A3‑R8‑S6 三轮对照（R1/R2/R3）]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %}) - S6 回调组诊断三轮重复摘要（验证草稿；不是动力学 PASS，也不放宽门禁）

### ⚠️ 问题与记录
- [已知问题清单]({% link docs/issues/known-issues.md %}) - 渲染异常、GNSS / IMU 频率与设定不一致、数值正确性无法核验、推进曲线与动力学精度未验收、官方示例默认 TF 树不含根边、开源许可证未全部核实；速度 / 位移已记录但精度未评价
- [源码与状态限定]({% link docs/issues/code-status.md %}) - HEAD差异、原场景未覆盖保存、许可证边界

</div>

---

## 技术栈

| 组件 | 版本 |
|:-----|:-----|
| Unity Editor | 6000.5.11f1 |
| ROS 2 | Jazzy |
| 操作系统 | Ubuntu 24.04 |
| 仿真基线 | MARUS 2.0 |

---

## 关于本文档

本文档使用 [Just the Docs](https://just-the-docs.com) Jekyll主题构建，托管在GitHub Pages。

- **路径**：所有本地文件路径已替换为环境变量占位符或可移植写法。
- **主题许可**：Just the Docs 主题为 MIT License（仓库根目录的 `LICENSE-just-the-docs.txt` 与 `NOTICE`）。
- **项目许可（未定）**：
  - 本仓库目前没有项目根 LICENSE；
  - 既有「源码遵循 MIT」与 README「文档内容: 项目文档」的表述不一致，已在 [开源许可证审计]({% link docs/operations/verification.md %}#开源许可证审计) 中记录；
  - 本轮不把文档内容改写成已确定的最终许可。
- **反馈**：欢迎通过 [GitHub Issues](https://github.com/NingWangDMU/usv-docs/issues) 反馈。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-07，Asia/Shanghai（UTC+8）<br>
· **保持不变**：已发布的运动、GNSS、推进、IMU / LiDAR / TF、许可证、2026-11-30 对称持续施力对照与 2026-12-02 记录器修订版 rev-20261202-1220 记录。<br>
· **增补**：表观纵荡阻尼辨识阶段汇总；2026-12-07 再增补 Stage-1C A-Hold A3-R8-S6 三轮对照入口（验证摘要草稿；不是动力学 PASS）。<br>
· **状态**：已发布（2026-12-07，PR #15）。<br>
· **版式**：「当前阶段 / 下一步」改为分条列表，按日期的记录与边界收入可展开列表，原文未删。
<br>· **2026-12-25**：Asia/Shanghai（UTC+8），同步「当前阶段 / 下一步」至 M15 结项后的主线进度；阶段 1 保持进行中（阶段性收尾、未整体关闭）。
<br>· **2026-12-26**：北京时间（Asia/Shanghai，UTC+8），同步「当前阶段 / 下一步」至 M16 结项后的主线进度；阶段 1 保持进行中（阶段性收尾、未整体关闭）。
<br>· **2026-12-30**：北京时间（Asia/Shanghai，UTC+8），微调首页、路线图与第一阶段结论页中阶段 1 的当前状态词为「阶段性收尾（遗留转出）」；历史记录与原有边界说明保持不变，阶段 1 仍不标成整体关闭。
<br>· **2027-01-02**：北京时间（Asia/Shanghai，UTC+8），增补 M17 实时只读遥测接入与域 47 端到端实测，以及检查点 ④ 操作清单【方案建议】；Unity Play 实时只读联调仍【未验证】。
