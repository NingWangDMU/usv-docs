---
title: M8 段 A 至段 E 验收记录
parent: 运行与验收
nav_order: 12
last_modified_date: 2026-12-21
description: M8「仿真-实艇统一部署接口与安全保护层」段 A 至段 E 验收记录：安全保护壳与双后端适配、离线 f1–f6 ×2、ROS 2 + Unity 锁步 + mcap（f1/f2/f3/f5 ×2）及完整 SHA-256。已正式结项（2026-12-21 北京时间，用户确认 M8 整体收口；PR #35 合并提交 `a7a1f4865c26821822d8492afafedb7d20efdc89`）【用户确认】（网页核对）【盒上核对】。
---

# M8 段 A 至段 E 验收记录
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .note }
> **本页性质**：M8 段 A 至段 E 验收记录。
>
> - 段 A 需求与接口冻结：2026-12-20 22:23 北京时间【用户确认】。
> - 段 B 至段 E 与终验时间：2026-12-20 22:37 至 2026-12-21 01:09 北京时间。
> - 结果只写观测值与落盘产物哈希；不设硬门限。
> - 已正式结项（2026-12-21 北京时间，用户确认 M8 整体收口；PR #35 合并提交 `a7a1f4865c26821822d8492afafedb7d20efdc89`）【用户确认】（网页核对）【盒上核对】。
> - 前序里程碑记录见 [M7 段 A 至段 E 验收记录]({% link docs/operations/m7-seg-a-e.md %})。

## 一行结论 {#m8-summary}

**结论摘要**

- **改动边界**：白名单新增 7 个文件；42 个受保护基线 0 改动；`Usv_M3_Calm.unity` 未改动。【本机实测】
- **主题**：仿真-实艇统一部署接口与安全保护层。
- **段 D**：离线 `f1`–`f6` × 2 遍共 12 条全部 `contract_ok=True`；锁死期非零输出 `0`；两遍 `telemetry.csv` 逐字节一致 `True`。
- **段 E-1**：`f1` 单场景 ROS 2 + Unity 锁步 + `mcap` 联调完成。
- **段 E-2**：`f1`/`f2`/`f3`/`f5` × 2 遍共 8 遍 `mcap` 均 `complete=True` / `unpack=True` / `replay=True`；全部 `contract_ok=True`；锁死期非零输出 `0`；`banned_hits=[]`。【本机实测】

- **主题**：仿真-实艇统一部署接口与安全保护层。
- **架构**：安全保护壳（模式状态机 + 看门狗 / 限幅 / 斜率 / NaN / 围栏）；双后端适配器（`SimRos2Backend` 与 `MockHardwareBackend`）；ROS 2 锁步桥与 `mcap` 强制重映射回放。
- **场景**：离线 `f1`–`f6`；ROS 2 锁步验收覆盖 `f1`/`f2`/`f3`/`f5`（`f4`/`f6` 边界见第 7 节）。
- **收口状态**：已正式结项（2026-12-21 北京时间，用户确认 M8 整体收口；PR #35 合并提交 `a7a1f4865c26821822d8492afafedb7d20efdc89`）【用户确认】（网页核对）【盒上核对】。

## 架构图 {#m8-architecture}

- **内容**：模式状态机、保护链、双后端统一部署、ROS 2 锁步与 `mcap` 重映射回放、Mock 串口帧。
- **下载**：[竖排 SVG]({{ '/assets/images/m8-architecture-20261221/m8-safety-dual-backend.svg' | relative_url }})

<figure class="stage2-fig">
  <a href="{{ '/assets/images/m8-architecture-20261221/m8-safety-dual-backend.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/m8-architecture-20261221/m8-safety-dual-backend.svg' | relative_url }}" alt="M8 安全保护层与双后端统一部署架构">
  </a>
  <figcaption>点击图片查看原尺寸</figcaption>
</figure>

## 1. 环境与基线 {#m8-env}

- **操作系统**：Ubuntu 本机。
- **Unity**：`6000.5.11f1`。
- **ROS 2**：Jazzy。
- **场景与船型**：`Usv_M3_Calm.unity`，单艇 `usv_a`；`Assets/Usv/Scenes/Usv_M3_Calm.unity` 未改动。
- **工程根目录**：下文路径相对 `$HOME/usv-projects/usv-platform/`。

### 1.1 核心架构与接口规格（段 A 冻结）【用户确认】

| 模块 | 结论 |
| --- | --- |
| 安全保护壳 | `training/m8_safety_shell.py`：上电默认 `DISARMED`（`0 N`） |
| 模式 | `DISARMED` / `MANUAL` / `AUTO` / `ESTOP`（锁死 `0 N`，仅显式 `reset_estop` 回 `DISARMED`） |
| 双后端 | `training/m8_backend_adapter.py`：`SimRos2Backend` 与 `MockHardwareBackend` |
| 锁步桥 | `training/m8_deploy_bridge.py`：只读导入 `m4_sim_link.SimLink`；退出 `finally` 归零推力 |

**表下详单**

1. **安全保护壳**：
   - 指令与里程计看门狗默认 `0.5 s`。
   - 推力限幅 `[-50, +50] N`。
   - 变化率限幅 `100 N/s`。
   - `NaN/Inf` 清洗。
   - ENU 地理围栏默认 `east ∈ [-5, 25] m`、`north ∈ [-5, 15] m`。
2. **`SimRos2Backend`**：
   - 话题对齐：`/usv/odom`、`/usv/thrusters/left/thrust`、`/usv/thrusters/right/thrust`、`/usv/safety_state`。
   - 锁步服务：`/usv/sim/reset`、`/usv/sim/step`。
   - 每拍 `0.10 s` = `5 × 0.02 s`。
3. **`MockHardwareBackend`**：
   - 14 字节 `0xAA 0x55` 帧 + CRC-16/CCITT。
   - 离线专属断连与 CRC 损坏注入。
4. **ROS 2 锁步桥与 `mcap`**：
   - 每拍发布推力与安全状态并推进 `call_step(5)`。
   - `mcap` 回放强制重映射 4 话题至 `/m8_replay_smoke/...`，不向在线 `/usv/*` 注入推力。

### 1.2 受保护基线【本机实测】

- **段 B 只读盘点**（2026-12-20 22:37 北京时间）：42 个受保护基线完整，7 个 M8 白名单目标就绪【本机实测】。
- **受保护基线终验**（2026-12-21 01:09 北京时间）：
  - `M3M4_20_FINAL_OK`（`logs/m4/seg_e_hashes_after.sha256` `e6015696081a326d3f94fb6b7ed6693b9900cb2ff7e39fba402ad67f2400341a`）
  - `M7_7_FINAL_OK` 全数一致
  - `Assets/Usv/Scenes/Usv_M3_Calm.unity` 未改动【本机实测】。

## 2. 分段验收时间线 {#m8-segments}

| 段 | 时间（北京时间） | 性质 | 状态 |
| --- | --- | --- | --- |
| A | 2026-12-20 22:23 | 需求与接口冻结 | 已冻结【用户确认】 |
| B | 2026-12-20 22:37 | 本机只读盘点 | 已完成【本机实测】 |
| C | 2026-12-20 22:37–22:42 | 隔离沙箱开发与单元测试 | 已完成【盒上模拟】 |
| D | 2026-12-20 23:26:50 | 离线全套 `f1`–`f6` × 2 | 已完成【本机实测】 |
| 白名单 / 单测 | 2026-12-21 00:09:25 | 7 文件最终 SHA-256 + `18/18` 单测 | 已完成【本机实测】 |
| E-1 | 2026-12-21 00:12:52–00:16:33 | ROS 2 + Unity 锁步 + `mcap` 单场景 `f1` | 已完成【本机实测】 |
| E-2 | 2026-12-21 00:34:53–01:01:49 | ROS 2 + Unity 锁步 + `mcap` 4 场景 × 2 遍 | 已完成【本机实测】 |
| 终验 | 2026-12-21 01:09 | 受保护基线终验 | 已完成【本机实测】 |

**表下详单**

1. **段 A**【用户确认】：冻结安全壳、双后端、锁步桥与 `mcap` 回放隔离口径。
2. **段 B**【本机实测】：42 个受保护基线完整；7 个 M8 白名单目标就绪。
3. **段 C**【盒上模拟】：
   - 段 B 盘点核对完成后开始；2026-12-20 22:42:54 北京时间汇报完成。
   - 在隔离沙箱完成安全保护壳、双后端适配器、锁步桥、故障套件、报告与单测。
   - `tests/test_m8_unit.py` 当时 `11/11` 正常（`0.37 s`）；后续 ROS 2 锁步适配修正后增至 `18/18`（见第 6.2 节）。
   - 离线 `f1`–`f6` × 2 遍返回码 `0`，6/6 符合安全契约，两遍 CSV 逐字节一致。
   - ROS 2 锁步模式当时仅完成代码编写，留待段 E 本机实测【未验证】。
   - 用户 Ubuntu 工程未改动。
4. **段 D / E-1 / E-2**：见第 3、4、5 节。
5. **终验**【本机实测】：`M3M4_20_FINAL_OK` 与 `M7_7_FINAL_OK` 全数一致；Unity 场景未改动。

## 3. 段 D 离线全套实测 {#m8-segd}

### 3.1 执行摘要【本机实测】

| 项目 | 记录 |
| --- | --- |
| 时间 | 2026-12-20 23:26:50 北京时间 |
| 输出目录 | `$HOME/usv-projects/usv-platform/logs/m8/seg_d_offline/` |
| 场景 | `f1`–`f6` × 2 遍，共 12 条 |
| 契约 | 全部 `contract_ok=True` |
| 锁死期非零输出 | `0` |
| 重复一致性 | 6 场景两遍 `telemetry.csv` 逐字节一致全为 `True` |

### 3.2 报告产物 SHA-256【本机实测】

| 文件 | SHA-256 |
| --- | --- |
| `M8_EVAL_REPORT.md` | `5a442fb0d63dc43c15b63238db7bb158e82675102f365b83b1514e0315e4420e` |
| `suite_summary.csv` | `193f8995fa165ad5d8815eebb6dd93e2aeb2b94246c9949b69ac01b150cd6e8c` |
| `overview_6faults.svg` | `ce299a3db0642656b91d44475164e22cf22db66c02a902b3f1cdcee984af3a86` |

## 4. 段 E-1：`f1` 单场景 ROS 2 + Unity 联调 {#m8-sege1}

### 4.1 执行摘要【本机实测】

| 项目 | 记录 |
| --- | --- |
| 时间 | 2026-12-21 00:12:52–00:16:33 北京时间 |
| 输出目录 | `$HOME/usv-projects/usv-platform/logs/m8/seg_e1_ros2_f1_v2/` |
| 场景 | `f1` × 1 遍 |
| 步数 | `201` |
| 契约 | `contract_ok=True` |

**表下详单**

1. **航行观测**：艇体从 `(0.000, 5.000, 0.000 rad)` 航行并转向至 `(2.385195 m, 5.099870 m, +0.213211 rad)`。
2. **上锁后**：`safe_left/right=0 N`，`u` 衰减至 `0.009064 m/s`。
3. **`bag_0.mcap`**：`858,190 B`；SHA-256 `901df9e8e3c456e451fc4abd34cf63b7ac0168ac4cf1dddea960ce5bc01759da`；`complete=true`、`unpack=true`、`replay=true`。

### 4.2 报告产物 SHA-256【本机实测】

| 文件 | SHA-256 |
| --- | --- |
| `M8_EVAL_REPORT.md` | `9834749ab958002681e3efbfc8d751e51a323be41ed88405c7c967cef00f7e58` |
| `suite_summary.csv` | `e7f682f8e2a4e47bb5239b55560cbc9cdb989c9d5658d214108112360d1067a4` |
| `overview_6faults.svg` | `0f21a21da28ee1df6a93440a91a15a17e8f5d100d9fa6fa285db74698254d6ad` |

## 5. 段 E-2：4 场景 × 2 遍 ROS 2 + Unity + `mcap` {#m8-sege2}

### 5.1 执行摘要【本机实测】

| 项目 | 记录 |
| --- | --- |
| 时间 | 2026-12-21 00:34:53–01:01:49 北京时间 |
| 输出目录 | `$HOME/usv-projects/usv-platform/logs/m8/seg_e2_ros2_4scenarios/` |
| 场景 | `f1` / `f2` / `f3` / `f5`，各 × 2 遍 |
| 契约 | 全部 `contract_ok=True`；锁死期非零输出 `0`；`banned_hits=[]` |
| bag 核验 | 8/8 `mcap` 均 `complete=True`、`unpack=True`、`replay=True` |

### 5.2 场景短表【本机实测】

| 场景 | 步数 | 模式轨迹 | 首次 ESTOP | 最大安全推力 | 斜率限幅步 | 两遍 CSV 一致 |
| --- | --- | --- | --- | --- | --- | --- |
| `f1_mode_lifecycle` | 201 | `DISARMED → AUTO → MANUAL → DISARMED` | — | `25.0000 N` | 1 | `True` |
| `f2_watchdog_timeout` | 161 | `DISARMED → AUTO → ESTOP → DISARMED` | `6.50 s`（`cmd_watchdog_timeout`） | `20.0000 N` | 1 | `True` |
| `f3_estop_latch_reset` | 201 | `DISARMED → AUTO → ESTOP → DISARMED → AUTO` | `5.00 s`（`software_estop`） | `30.0000 N` | 3 | `True` |
| `f5_nan_clamp_slew` | 181 | `DISARMED → AUTO → DISARMED` | — | `50.0000 N` | 22 | `True` |

**表下详单**

1. **`f1_mode_lifecycle`**（×2）：
   - `telemetry.csv` SHA-256 `0ffd59d35d51ee2f8aa1fd90bafa2b5624d7a94e2c3938c153f8ca4720f5eb55`（与段 E-1 逐字节一致）。
   - `mcap` `858,190 B`；`run_1` `b9545aa0c520d04389b1bcdb709d647c361649df83c4287042333d0c66b5fffc`；`run_2` `dc1c5e8bb1cc1322466091975ccd61cad2542050fcbe137c2da344b20e1a24ff`。
   - 计数：`odom 1001` / `safety_state 201` / 左右推力 `202`。
2. **`f2_watchdog_timeout`**（×2）：
   - ESTOP `1` 次；`telemetry.csv` `3aaa8cf48a910d76656dfcc127babea8124173024a34a49843f941ac52c895fd`。
   - `mcap` `690,169 B`；`run_1` `5d351f02f8c5477248505617e78e0ea0505c635f6c942018cbe3934ee6c82b10`；`run_2` `8ba7315bc4f4b30242aa297f4d124d056b000eed939c34ec5abaa3ab12c52e7a`。
   - 计数：`odom 801` / `safety_state 161` / 左右推力 `162`。
3. **`f3_estop_latch_reset`**（×2）：
   - ESTOP `1` 次；`telemetry.csv` `932161d280e7cde0766c2631f0af6b7443f58562aef348cd791a934bfcdde636`。
   - `mcap` `858,354 B`；`run_1` `fe0319dfc195365015fc273c66afc4f6e35c903b36c26e889dbdd2f77259ba69`；`run_2` `298fe520042104fa27f746fd6fdfb45f09ad004a460a3d6e025969d8328e79bb`。
   - 计数：`odom 1001` / `safety_state 201` / 左右推力 `202`。
4. **`f5_nan_clamp_slew`**（×2）：
   - 限幅 `60` 步、斜率限幅 `22` 步、`NaN` 清洗 `20` 步。
   - `telemetry.csv` `0a646c3b6131e114ad7c0d451e30d5315dabd5022dba9491f259383e9e6b94fd`。
   - `mcap` `774,077 B`；`run_1` `644fa21ab7bdd0c1ddbb494868b996c4b68ff67ee58821f4359d06cfdb22eef5`；`run_2` `85a92f02086f974f41d5c2f5cc01fac6c3d63fe3f1cd4ca4ea5344445cacf60c`。
   - 计数：`odom 901` / `safety_state 181` / 左右推力 `182`。

### 5.3 段 E-2 报告产物 SHA-256【本机实测】

| 文件 | SHA-256 |
| --- | --- |
| `M8_EVAL_REPORT.md` | `43fe3de7780510f160ab9545ae66b9b53eee32471a6a611f2606d3081a9c0356` |
| `suite_summary.csv` | `30e5d891f2dd305925ac9bcdf87c5b55903cc8e4f3dd3245b182aaa5bae88612` |
| `overview_6faults.svg` | `aed46777e49f50381c1492f5d95a80770bd699eb97fae637502ce1d6001ce651` |

## 6. 白名单文件与单元测试 {#m8-hashes}

### 6.1 M8 白名单 7 个文件最终 SHA-256【本机实测】

时间：2026-12-21 00:09:25 北京时间。

| 文件 | SHA-256 |
| --- | --- |
| `training/m8_safety_shell.py` | `57798066363253849f755a169ce75496506c070d19b42021557198ebc62f84c8` |
| `training/m8_backend_adapter.py` | `9370e8c00adcb610fdb0a7ec5ac75afd161d4be1dadfa43368b703b663faf1e2` |
| `training/m8_deploy_bridge.py` | `4b3a183534412413016b28b83e018a051db3941c955a9055e672e2c999f75a46` |
| `training/m8_fault_suite.py` | `99c1a30036eb6bccc0d728b0578c2c90e8c4a85db93707e129edc124a09edd6f` |
| `training/m8_report.py` | `04587f8460053e42ae4ba79d6a162ab8e77be5f50ff95a9bb6acda80d3197e9f` |
| `config/eval/m8_safety_suite_v1.json` | `e98a671b18d9c1088101ff1ea5111e73acbef6540d03ba4c231daa4c1a3ed316` |
| `tests/test_m8_unit.py` | `b60d44f8fe54fe1f5bbad126644ab0248310ea57d5a5eeaeb2b30bd3b34df2f0` |

### 6.2 单元测试【本机实测】

| 项目 | 记录 |
| --- | --- |
| 文件 | `tests/test_m8_unit.py` |
| 结果 | `18/18` 正常 |
| 耗时 | `0.21 s` |
| 时间 | 2026-12-21 00:09:25 北京时间 |

## 7. 已知边界与后续项 {#m8-boundary}

| 类别 | 结论 |
| --- | --- |
| `f4` 地理围栏 | 离线模型下 × 2 遍已实测；Unity ENU 朝东配置下因 `geofence_max_east_m = 25 m` 尚未单跑【未验证】 |
| `f6` 串口故障 | `MockHardwareBackend` 离线专属，× 2 遍已实测；ROS 2 锁步模式不触发串口 CRC 故障 |
| Unity 场景 | `Usv_M3_Calm.unity` 未改动 |
| 受保护基线 | `M3M4_20_FINAL_OK` 与 `M7_7_FINAL_OK` 全数一致 |
| 本页状态 | 已正式结项（2026-12-21 北京时间，用户确认 M8 整体收口；PR #35 合并提交 `a7a1f4865c26821822d8492afafedb7d20efdc89`） |

**表下详单**

1. **`f4`**：离线已覆盖；ROS 2 + Unity 朝东单跑仍【未验证】。
2. **`f6`**：仅离线 Mock 串口路径覆盖；不扩展为实艇真机 CRC 验收。
3. **本页状态**：已正式结项（2026-12-21 北京时间，用户确认 M8 整体收口；PR #35 合并提交 `a7a1f4865c26821822d8492afafedb7d20efdc89`）【用户确认】（网页核对）【盒上核对】。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-21，北京时间（Asia/Shanghai，UTC+8）<br>
· **状态**：已正式结项（2026-12-21 北京时间，用户确认 M8 整体收口；PR #35 合并提交 `a7a1f4865c26821822d8492afafedb7d20efdc89`）【用户确认】（网页核对）【盒上核对】。
