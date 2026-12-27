---
title: M7 段 A 至段 E 验收记录
parent: 运行与验收
nav_order: 11
last_modified_date: 2026-12-20
description: M7「仿真环境扰动、传感器噪声与避障闭环」段 A 至段 E 验收记录：独立 m7 外层封装与改进 APF、4 场景 × 2 遍 ROS 2 + Unity + mcap 套件、离线与实机冒烟产物及 SHA-256。已正式结项（2026-12-20 北京时间，用户确认 M7 整体收口；PR #33 合并提交 `015b0ac9be36373d232c07062ad8d79f628e64b8`）【用户确认】（网页核对）【盒上核对】。
---

# M7 段 A 至段 E 验收记录
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .note }
> **本页性质**：M7 段 A 至段 E 验收记录。
>
> - 段 A 定位与需求冻结：2026-12-20 01:05–01:10 北京时间【用户确认】。
> - 段 B 至段 E 实测时间：2026-12-20 01:10 至 15:07:48 北京时间。
> - 结果只写观测值与落盘产物哈希；不设硬门限。
> - 已正式结项（2026-12-20 北京时间，用户确认 M7 整体收口；PR #33 合并提交 `015b0ac9be36373d232c07062ad8d79f628e64b8`）【用户确认】（网页核对）【盒上核对】。
> - 前序里程碑记录见 [M6 段 A 至段 E 验收记录]({% link docs/operations/m6-seg-a-e.md %})。

## 一行结论 {#m7-summary}

**结论摘要**

- **改动边界**：白名单新增 7 个文件；35/35 受保护基线文件 0 改动；零 Unity 场景改动。【本机实测】
- **主题**：扰动 / 噪声 / 障碍闭环。
- **段 D**：离线冒烟产物落盘。
- **段 E-1**：`s3` 单场景实机冒烟完成。
- **段 E-2**：完整 4 场景 × 2 遍 ROS 2 + Unity + `mcap` 套件返回码 `0`。
- **结果**：8/8 遍全部到达、0 碰撞；同场景两遍 CSV 逐字节一致 `True`。
- **bag 核验**：8/8 `bag_verify.json` 均 `complete=True` / `unpack=True` / `replay=True`；`banned_hits: []`。【本机实测】

- **主题**：仿真环境扰动、传感器噪声与避障闭环（实艇真机接口延后至 M8）。
- **架构**：独立 `m7` ROS 2 外层封装与对齐离线模型；改进 APF 叠加于 `LosGuidance`；复用 `M5Controller` PID 与 `ThrustAllocator`；参数归零时逐字节退化至 M5/M6 静水基线。
- **场景**：`s1` 流场直线、`s2` 噪声折线、`s3` 静态障碍、`s4` 动态障碍 + 扰动；每场景 2 遍。
- **收口状态**：已正式结项（2026-12-20 北京时间，用户确认 M7 整体收口；PR #33 合并提交 `015b0ac9be36373d232c07062ad8d79f628e64b8`）【用户确认】（网页核对）【盒上核对】。

## 1. 环境与基线 {#m7-env}

- **操作系统**：Ubuntu 本机。
- **Unity**：`6000.5.11f1`。
- **ROS 2**：Jazzy。
- **场景与船型**：`Usv_M3_Calm.unity`，单艇 `usv_a`；全程零 Unity 场景改动。
- **工程根目录**：下文路径相对 `$HOME/usv-projects/usv-platform/`。

### 1.1 架构对齐参数（段 A 冻结）【用户确认】

| 参数 | 取值 |
| --- | --- |
| 纵荡合力 | `tau_x = tl + tr` |
| 艏摇力矩 | `tau_n = left_y_m * (tr - tl)` |
| 左桨横向力臂 | `left_y_m = 0.4 m` |
| 单桨推力上限 | `t_max_n = 50.0 N` |
| 坐标系 | ENU / FLU |
| APF 叠加 | 改进 APF 叠加于 `LosGuidance`（`4.0 s` 动态前瞻与绕尾切向转向） |
| 控制复用 | `M5Controller` PID 与 `ThrustAllocator` |
| 退化条件 | 扰动 / 噪声 / 障碍参数归零时逐字节退化至 M5/M6 静水基线 |

### 1.2 受保护基线【本机实测】【用户确认】

- **35 个受保护基线文件**：
  - 20 个 M3/M4 文件，清单 `logs/m4/seg_e_hashes_after.sha256`，SHA-256 `e6015696081a326d3f94fb6b7ed6693b9900cb2ff7e39fba402ad67f2400341a`
  - 8 个 M5 文件
  - 7 个 M6 文件
- **Unity 场景**：`Usv_M3_Calm.unity` 全程零改动。
- **M7 全程**：白名单新增，35/35 受保护文件 0 改动；终验标记 `M3M4_20_AFTER_OK`、`M5M6_15_AFTER_OK`。

## 2. 分段验收时间线 {#m7-segments}

| 段 | 时间（北京时间） | 性质 | 状态 |
| --- | --- | --- | --- |
| A | 2026-12-20 01:05–01:10 | 定位与需求冻结 | 已冻结【用户确认】 |
| B–C | 2026-12-20 01:10–01:37 | 只读盘点 + 隔离沙箱开发与单测 | 已完成【本机实测】 |
| D | 2026-12-20 01:38–01:45 | 白名单落盘 + 离线冒烟 | 已完成【本机实测】 |
| E-1 | 2026-12-20 13:45–13:59 | 单场景 `s3` ROS 2 + Unity + `mcap` 冒烟 | 已完成【本机实测】 |
| E-2 | 2026-12-20 14:20:58–15:07:48 | 完整 4 场景 × 2 遍 ROS 2 + Unity + `mcap` 套件 | 已完成【本机实测】 |

**表下详单**

1. **段 A 冻结范围**【用户确认】：
   - 主题为仿真环境扰动、传感器噪声与避障闭环；实艇真机接口延后至 M8。
   - 独立 `m7` ROS 2 外层封装与对齐离线模型；零 Unity 场景改动。
   - 改进 APF 叠加于 `LosGuidance`；复用 `M5Controller` PID 与 `ThrustAllocator`。
   - 扰动 / 噪声 / 障碍参数归零时逐字节退化至 M5/M6 静水基线。
   - 受保护基线 35 个文件 + `Usv_M3_Calm.unity` 全程零改动。
2. **段 B–C**【本机实测】：
   - Ubuntu 本机只读盘点，并在隔离沙箱完成模块开发与单元测试。
   - `tests/test_m7_unit.py` 8/8 用例绿灯（`0.23s`）。
   - 总览 SVG 静态检查合规。
3. **段 D**【本机实测】：
   - 7 个白名单文件落盘 `$HOME/usv-projects/usv-platform`。
   - 落盘前后核验 35/35 受保护基线零改动。
   - `pytest` 8/8 绿灯（`0.23s`）。
   - 离线冒烟产物见第 3 节。
4. **段 E-1 / E-2**：见第 4、5 节。

## 3. 段 D 离线冒烟产物 {#m7-segd}

目录：`$HOME/usv-projects/usv-platform/logs/m7/seg_d_offline/report/`【本机实测】

| 文件 | SHA-256 |
| --- | --- |
| `M7_EVAL_REPORT.md` | `0d4858d53af7b8c1752b67a0d46b7b40826c3328ebe397002789d85e61bcfdd2` |
| `suite_summary.csv` | `1121e74d86a39d577fc610ad07b58af0995cdc3dea257bf3f3ef32efa173e0ec` |
| `overview_4scenarios.svg` | `1da6670e37a67e0aea2653de7431251eefeebeedfeeafac534e432a00d4def6d` |

- `M7_EVAL_REPORT.md` 记录 `banned_hits: []`【本机实测】。

## 4. 段 E-1：`s3` 单场景实机冒烟 {#m7-sege1}

### 4.1 执行摘要【本机实测】

| 项目 | 记录 |
| --- | --- |
| 时间 | 2026-12-20 13:45–13:59 北京时间 |
| 环境 | ROS 2 Jazzy + Unity `6000.5.11f1` + `rosbag2 mcap` |
| 输出目录 | `$HOME/usv-projects/usv-platform/logs/m7/seg_e1_smoke_s3_v2` |
| 场景 | `s3`（静态障碍） |

**表下详单**

1. **脚本补丁**：修复 `m7_eval_suite.py` 中 `PosixPath` JSON 序列化（`str(bag_dir)`），补丁后复跑完成【本机实测】。
2. **运行观测**：`693` 步；`cte_rmse=1.5302 m`；`min_clr=0.5922 m`；0 碰撞。
3. **`bag_0.mcap`**：`2,972,235 B`；SHA-256 `67f5b29f4976772becbdf919472a22b025b6e3408e3e117f8480fd2f78d079ec`；`8,307` 条消息；`unpack=true`；`replay=true`。
4. **单测与基线**：`pytest` 8/8 绿灯（`0.28s`）；35/35 基线零改动。

## 5. 段 E-2：完整 4 场景 × 2 遍套件 {#m7-sege2}

### 5.1 执行摘要【本机实测】

| 项目 | 记录 |
| --- | --- |
| 时间 | 2026-12-20 14:20:58–15:07:48 北京时间 |
| 输出目录 | `$HOME/usv-projects/usv-platform/logs/m7/seg_e2_ros2_suite/` |
| 套件结果 | 返回码 `0`；`banned_hits: []` |
| 到达与碰撞 | 8/8 遍全部到达；0 碰撞 |
| 重复一致性 | 同场景两遍 CSV 逐字节一致 `True` |
| bag 核验 | 8/8 `bag_verify.json` 均 `complete=True`、`unpack=True`、`replay=True` |
| 终验基线 | `M3M4_20_AFTER_OK`；`M5M6_15_AFTER_OK` |

### 5.2 运行指标短表【本机实测】

| 场景 | 航线 | 步数 | 到达 | CTE RMSE (m) | CTE Max (m) | 最小安全余量 (m) | 碰撞 | APF 步数 | max_dist_T (N) | 两遍 CSV 一致 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `s1` | `m7_s1_current_line` | 552 | `True` | 0.1413 | 0.1637 | — | 0 | 0 | 5.379 | `True` |
| `s2` | `m7_s2_noise_polyline` | 488 | `True` | 0.8088 | 1.9855 | — | 0 | 0 | 0.000 | `True` |
| `s3` | `m7_s3_static_obs` | 693 | `True` | 1.5302 | 2.9235 | 0.5922 | 0 | 581 | 0.000 | `True` |
| `s4` | `m7_s4_dynamic_obs_disturb` | 654 | `True` | 1.1975 | 2.4768 | 0.3488 | 0 | 454 | 4.222 | `True` |

**表下详单**

1. **`s1`**：流场直线；最小安全余量记为 `—`；`apf_steps=0`。
2. **`s2`**：噪声折线；最小安全余量记为 `—`；`apf_steps=0`；`max_dist_T=0.000 N`。
3. **`s3`**：静态障碍；`min_clr=0.5922 m`；`apf_steps=581`。
4. **`s4`**：动态障碍 + 扰动；`min_clr=0.3488 m`；`apf_steps=454`；`max_dist_T=4.222 N`。
5. **重复性**：四场景同场景两遍 CSV 均为逐字节一致 `True`。

### 5.3 `rosbag2`（`mcap`）核验短表【本机实测】

| 场景 | 遍 | 消息条数 | 字节 | SHA-256 |
| --- | --- | --- | --- | --- |
| `s1` | 1 | 6602 | 2,365,898 | `ca754ff4ad3cbb174e190cf3d74b026a38cd204c483187dd16be4311b0ffc347` |
| `s1` | 2 | 6615 | 2,370,225 | `245c12f8d20059ff35f12483280564cf1e6c9e2bac4067505970a1a518e2f46e` |
| `s2` | 1 | 5848 | 2,097,844 | `4fe8a4d24f45d4c8a8a3b35bc439506ecf8d59f5fb3251793d3e8e808ac76b1d` |
| `s2` | 2 | 5847 | 2,097,073 | `8dab0b45373ff939fe52a23adcb24a9e8e1b2a09b6862d92aee7dd834fe2c356` |
| `s3` | 1 | 8305 | 2,972,117 | `1381bd686a005aea4faec32cb72c400fe6d1c482ed89b14af60354c8c0aa4ac4` |
| `s3` | 2 | 8308 | 2,973,006 | `5d6d6de1fbb2150efc2231f799c979f47949e04991ac401c54cf0fe2574d88b3` |
| `s4` | 1 | 7840 | 2,806,554 | `eda3f017891e696e0c011ede920d1d0779da5a1391a5fdea92e2a64e4a9f0d70` |
| `s4` | 2 | 7839 | 2,805,783 | `adcf7d6f27290cd19a54c41a8ead30099ffddcc53959b65f776b513e1a0dc2bb` |

- 8/8 `bag_verify.json` 均 `complete=True`、`unpack=True`、`replay=True`【本机实测】。

## 6. 报告产物与白名单文件 SHA-256 {#m7-hashes}

### 6.1 段 E-2 报告产物【本机实测】

目录：`$HOME/usv-projects/usv-platform/logs/m7/seg_e2_ros2_suite/report/`

| 文件 | SHA-256 |
| --- | --- |
| `M7_EVAL_REPORT.md` | `fe7b4a3372f2190e941c72703324a3ba62492df1ffd036fc41274863d4e423fa` |
| `suite_summary.csv` | `4a3c6043be9e0c97d6146b58427d5fc32878ab42427832865f0f4267e67418ef` |
| `overview_4scenarios.svg` | `c187cc14a2066910f3bbf3129f94b17f26befe2cd6aa99abd0e6f7e0faa31147` |

### 6.2 M7 白名单新增 7 个文件（含段 E-1 批准的序列化补丁）【本机实测】

| 文件 | SHA-256 |
| --- | --- |
| `training/m7_disturbance.py` | `942440f4d42b8e288c62ede1d1afdbb6adb52a2febf7c0bf3c0e10897cacd2f0` |
| `training/m7_obstacles_apf.py` | `8648bb2dc56c497b972652bd760884375d99b0f6abc8090c2c6c995de4d7d0bc` |
| `training/m7_closed_loop.py` | `b66fd0c668160b7c8bf240a1fa2dc57925fc799ea9356b5ffcd910c994b8932d` |
| `training/m7_eval_suite.py` | `100ad57b0af021733992ef134c6dcd53ddeec34f80808e9349f1a5b4d90acbe8` |
| `training/m7_report.py` | `3e5605b62191bec2f93d7257fea74db6c21b5028f3d10995e86ecead839a1ec3` |
| `config/eval/m7_disturb_obs_suite_v1.json` | `e67aabb2547d39dbfdef13e013bd514c8a43b8d639821a0663f95633b5c5f6cf` |
| `tests/test_m7_unit.py` | `7fb89fa6fa1dcbd8dfb2c5d4e5dd3a2ed9165cdfda663917714bc6ced94a8c3f` |

## 7. 已知边界与后续项 {#m7-boundary}

| 类别 | 结论 |
| --- | --- |
| 实艇接口 | 实艇真机接口延后至 M8，不在本里程碑范围 |
| Unity 场景 | `Usv_M3_Calm.unity` 全程零改动；扰动 / 噪声 / 障碍均在 `m7` 外层封装内 |
| 受保护基线 | 35/35 文件 0 改动（含 20 个 M3/M4 + 8 个 M5 + 7 个 M6） |
| 本页状态 | 已正式结项（2026-12-20 北京时间，用户确认 M7 整体收口；PR #33 合并提交 `015b0ac9be36373d232c07062ad8d79f628e64b8`） |

**表下详单**

1. **范围**：本里程碑覆盖仿真扰动、传感器噪声与避障闭环；实艇真机接口留待 M8。
2. **退化**：扰动 / 噪声 / 障碍参数归零时，行为逐字节退化至 M5/M6 静水基线【用户确认】。
3. **本页状态**：已正式结项（2026-12-20 北京时间，用户确认 M7 整体收口；PR #33 合并提交 `015b0ac9be36373d232c07062ad8d79f628e64b8`）【用户确认】（网页核对）【盒上核对】。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-20，北京时间（Asia/Shanghai，UTC+8）<br>
· **状态**：已正式结项（2026-12-20 北京时间，用户确认 M7 整体收口；PR #33 合并提交 `015b0ac9be36373d232c07062ad8d79f628e64b8`）【用户确认】（网页核对）【盒上核对】。
