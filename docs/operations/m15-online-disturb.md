---
title: M15 联机扰动注入与扰动下联机验证记录
parent: 运行与验收
nav_order: 19
last_modified_date: 2026-12-29
description: M15「Unity 联机侧风、浪、流扰动注入与扰动下联机验证」记录：方式甲新增扰动注入、段 D 写入与编译、段 E 零扰动回归与优先扰动联机，以及完整批次在 M5 强横流处的安全停机。M15 联机验证结项，full_135 止步于 M5 强横流安全门禁，暂不重跑。
---

# M15 联机扰动注入与扰动下联机验证记录
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .note }
> **本页性质**：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
>
> - 立项：2026-12-24 22:44 北京时间【用户确认】。
> - 段 A 锁定：2026-12-24 23:17 北京时间【用户确认】。
> - 方式甲锁定：2026-12-24 23:32 北京时间【用户确认】。
> - 段 C 决定：2026-12-24 23:43 北京时间【用户确认】。
> - 段 D、段 E：2026-12-25 12:20–14:34 北京时间在本机完成【本机实测】。
> - 前序记录见 [M14 迎头风流扰动重训记录]({% link docs/operations/m14-headon-retrain.md %})。

## 一行结论 {#m15-summary}

**M15 按方式甲在 Unity 联机侧加入风、浪、流扰动注入，只新增文件与场景副本 `Usv_M15_Disturb.unity`**【本机实测】。

- **段 D**：写入 20/20 个新增文件，Python 单测 `17/17 ok`，Unity EditMode 修正 1 处浮点写法后为 `3/3 ok`【本机实测】。
- **段 E**：零扰动 `calm_9` 为 9/9，与 M14 段 E 联机差值均为 `±0.0000 m`；优先扰动 `priority_45` 为 45/45，安全事件 0，联机与离线终距绝对差均值 `0.0144 m`、最大 `0.0579 m`【本机实测】。
- **完整批次与边界**：`full_135` 在 `m5_los_pid_baseline` 的 `current_heavy_left_beam` / `v2_sym104_goal_se` 触发 `safety=97` 后按安全门禁停机，未生成 `full_135/m15_eval.json`；本页只逐项记录结果，不作总体验收判定【本机实测】【方案建议】。

- **工程根目录**：下文路径相对 `$HOME/usv-projects/usv-platform/`。
- **场景**：原场景 `Usv_M3_Calm.unity` 未改；联机使用副本 `unity/usv-sim/Assets/Usv/Scenes/Usv_M15_Disturb.unity`【本机实测】。
- **本页状态**：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。

## 1. 范围与决定 {#m15-scope}

| 时间（北京时间） | 决定 |
| --- | --- |
| 2026-12-24 22:44 | 立项为 Unity 联机侧扰动注入与扰动下联机验证【用户确认】 |
| 2026-12-24 23:08 | 段 A 5 项按推荐确认【用户确认】 |
| 2026-12-24 23:17 | 锁定段 A 冻结稿【用户确认】 |
| 2026-12-24 23:32 | 锁定方式甲【用户确认】 |
| 2026-12-24 23:43 | 段 C 4 项按推荐确认【用户确认】 |
| 2026-12-25 02:07 | 确认 `MaxLineBytes = 1024` 等加固【用户确认】 |

**表下详单**

1. **注入方式**【用户确认】：方式甲，Unity 动力学层注入；新增 `Assets/Usv/M15/` 与 3 个 `.asmdef`。
2. **场景**【用户确认】：不改 `Usv_M3_Calm.unity`；扰动联机使用另存副本。
3. **对照口径**【用户确认】：
   - 零扰动回归沿用 `0.02 m`。
   - 联机与离线只列差值，不设阈值。
   - 联机只跑留出集 3 个用例。
4. **通道**【用户确认】：方案 P1，端口 `47561`，`SET_DISTURB` 为 16 段。
5. **加固偏离**【用户确认】：`M15InternalChannel.MaxLineBytes = 1024`；既有 M3 通道仍为 512 字节。

## 2. 段 D 写入与编译 {#m15-seg-d}

| 步骤 | 本机时间（北京时间） | 结果 |
| --- | --- | --- |
| D-1 预检 | 2026-12-25 12:20:54 | `PRECHECK_OK files=20 baseline=7`，`DRY_RUN_RC=0` |
| D-2 写入 | 2026-12-25 12:32:07–12:32:08 | 写入 20/20，`MANIFEST_CHECK_20=OK`，`17/17 ok` |
| D-3 EditMode | 2026-12-25 12:35:59–12:39:52 | 首次 `2/3 ok`；修正后 `3/3 ok failed=0` |
| D-4 场景副本 | 2026-12-25 12:43:55–12:44:17 | 生成场景副本，7 个保护基线未变 |

**表下详单**

1. **D-2**【本机实测】：`tests/test_m15_unit.py` 为 `17/17 ok`，使用真实检查点。
2. **D-3**【本机实测】：
   - 首次仅 `M15DisturbTests.cs` 第 114 行 `0.02` 有浮点精度差，`CS_ERROR_LINES=0`。
   - 经用户批准改为 `(double)0.02f`【用户确认】。
   - 重跑 `UNITY_RC=0`，`EDITMODE_SUMMARY=3/3 ok failed=0`。
   - 修正后该文件 SHA-256 为 `1b24711ff85097a13f0e25d314a2819753ac968448d056ad567da7ec846405b9`。
3. **D-4**【本机实测】：
   - `Usv_M15_Disturb.unity` 为 `15365` B。
   - SHA-256 `8339e060bc2738851b366317968439ae63181221f053f27948d11cc95e34f0ec`。
   - `lockstepEnabled: 1`，`internalPort: 47561`。

## 3. 段 E 联机验证 {#m15-seg-e}

| 步骤 | 本机时间（北京时间） | 结果 |
| --- | --- | --- |
| E-1a 前置检查 | 2026-12-25 13:06:51–13:06:52 | `CHECK_ONLY_RC=0` |
| E-1b `calm_9` | 2026-12-25 13:18:21–13:20:51 | 9/9，安全事件 0 |
| E-2 `priority_45` | 2026-12-25 13:32:12–13:43:30 | 45/45，安全事件 0 |
| E-3 `full_135` | 2026-12-25 13:50:00–14:16:33 | `EVAL_RC=3`，安全停机 |
| E-4 停服复核 | 2026-12-25 14:34:15 | `M15_SEG_E4_POSTCHECK_RESULT=OK` |

### 3.1 零扰动 `calm_9`【本机实测】

| 策略 | 到达率 | 终距均值 | 终距最差 | 平滑度 |
| --- | ---: | ---: | ---: | ---: |
| `m14_candidate` | 100% | 0.2667 m | 0.3031 m | 0.2088 N |
| `m12_candidate_0p02_20261225` | 100% | 0.3119 m | 0.4001 m | 0.1392 N |
| `m5_los_pid_baseline` | 100% | 1.1382 m | 1.6928 m | 0.1494 N |

- **回归**：对照 M14 段 E 联机，阈值 `0.02 m`，`all_within_tol=True`，9/9 差值均为 `±0.0000 m`。
- **录包**：位姿、速度真值各 `27009/27009` 帧一致，缺帧 0，跳变 0。

### 3.2 优先扰动 `priority_45`【本机实测】

| 策略 | 组合 | 到达率 | 终距均值 | 终距最差 | 平滑度 |
| --- | --- | ---: | ---: | ---: | ---: |
| `m14_candidate` | `wind_heavy_head_on` | 100% | 0.7786 m | 1.1983 m | 0.2033 N |
| `m14_candidate` | `current_medium_head_on` | 33.3% | 1.8666 m | 2.9272 m | 0.1470 N |
| `m14_candidate` | `wind_medium_left_beam` | 100% | 0.2919 m | 0.4077 m | 0.1890 N |
| `m14_candidate` | `wind_heavy_left_beam` | 100% | 0.2817 m | 0.5094 m | 0.1906 N |
| `m14_candidate` | `current_light_left_beam` | 100% | 0.2921 m | 0.4258 m | 0.1877 N |
| `m12_candidate_0p02_20261225` | `wind_heavy_head_on` | 33.3% | 1.9609 m | 2.8905 m | 0.0990 N |
| `m12_candidate_0p02_20261225` | `current_medium_head_on` | 33.3% | 3.4792 m | 4.6434 m | 0.0871 N |
| `m12_candidate_0p02_20261225` | `wind_medium_left_beam` | 100% | 0.1103 m | 0.1738 m | 0.2273 N |
| `m12_candidate_0p02_20261225` | `wind_heavy_left_beam` | 100% | 0.1377 m | 0.1779 m | 0.2069 N |
| `m12_candidate_0p02_20261225` | `current_light_left_beam` | 100% | 0.1083 m | 0.1649 m | 0.2301 N |
| `m5_los_pid_baseline` | `wind_heavy_head_on` | 100% | 1.2675 m | 1.8095 m | 0.1441 N |
| `m5_los_pid_baseline` | `current_medium_head_on` | 33.3% | 1.8141 m | 2.5877 m | 0.1304 N |
| `m5_los_pid_baseline` | `wind_medium_left_beam` | 100% | 1.2659 m | 1.6204 m | 0.1495 N |
| `m5_los_pid_baseline` | `wind_heavy_left_beam` | 100% | 1.5234 m | 1.6835 m | 0.1538 N |
| `m5_los_pid_baseline` | `current_light_left_beam` | 100% | 1.2771 m | 1.6186 m | 0.1501 N |

- **范围**：5 项优先组合，不含波浪。
- **联机与离线**：45/45 匹配；绝对差均值 `0.0144 m`，最大 `0.0579 m`。
- **最大差值位置**：`m14_candidate` / `wind_heavy_left_beam` / `v2_sym104_goal_se`，联机 `0.5094 m`，离线 `0.4515 m`。
- **录包**：位姿、速度真值各 `135045/135045` 帧一致，缺帧 0，跳变 0，`clean_align_ok=True`。

### 3.3 完整批次 `full_135`【本机实测】

| 项目 | 记录 |
| --- | --- |
| 停机位置 | `m5_los_pid_baseline` / `current_heavy_left_beam` / `v2_sym104_goal_se` |
| 安全计数 | `safety=97` |
| 返回码 | `EVAL_RC=3` |
| 结果文件 | 未生成 `full_135/m15_eval.json` |
| 录包 | `full_135_bag_0.mcap` 已留存 |

**表下详单**

1. **停机前范围**【盒上核对】：
   - 安全事件非零时立即停止。
   - 按执行顺序，`m14_candidate` 与 `m12_candidate_0p02_20261225` 已各跑完 15 个非零组合，安全事件为 0。
   - `m5_los_pid_baseline` 在停机组合前已跑完 5 个非零组合，安全事件为 0。
   - 这些回合的逐项指标未写入结果文件【未验证】。
2. **未完成部分**：`m5_los_pid_baseline` 的停机回合之后未执行【未验证】。
3. **对齐**：评测返回码非 0 时不执行事后对齐；`full_135` 录包对齐结果【未验证】。
4. **后续**：用户选择结束联机批次并进入段 E-4【用户确认】。

### 3.4 停服复核【本机实测】

- **端口**：`30052` 与 `47561` 均已关闭。
- **进程**：推力转换、里程计合成、锁步节点、适配器、录包均为 0。
- **哈希**：`HASH_8_RC=0`，7 个保护基线与 `Usv_M15_Disturb.unity` 均未变。
- **产物**：`logs/m15_online` 共 15 个文件。

**核心产物与检查点哈希**【本机实测】

| 项目 | 路径 | SHA-256 |
| --- | --- | --- |
| M14 候选检查点 | `artifacts/m14_r3_train_offline/lambda_0p01/seed_20261229/m14_r3_policy_warm_lambda_0p01_seed_20261229.npz` | `a52a1769489000f5168a772895ae4d6d7eebdb75e18d4074dead48f56303eee3` |
| M12 候选检查点 | `artifacts/m12_train_offline/lambda_0p02/seed_20261225/m12_v2_policy_lambda_0p02_seed_20261225.npz` | `b337ead9bc6e3cf1605b22a97037696c709db11c1f673cc7595ceaa69fc75433` |
| `calm_9` 评测 | `logs/m15_online/calm_9/m15_eval.json` | `0337d00837decc18d81b2141818416b006d9ed4cbbf5334bb534d8ea8aedbad6` |
| `calm_9` 对齐 | `logs/m15_online/calm_9_align.json` | `a6b68829469ffcdb00bb2eddb21b43ca5b583a9019a8a647564bd24bb538079f` |
| `calm_9` 录包 | `logs/m15_online/calm_9_bag/calm_9_bag_0.mcap` | `a04831c5d3fc3480baac8aa23a1a51e9fd15b08d8a3664fa7cbbc3c79f1b6e1c` |
| `priority_45` 评测 | `logs/m15_online/priority_45/m15_eval.json` | `9bb6f26dbf1e925cd85b9bd7b17c99efe3f980e2621916caf32d9b2f83fe5db7` |
| `priority_45` 对齐 | `logs/m15_online/priority_45_align.json` | `46fddda1bf12a0005338d1518193bc85fab1c5b4e3b64dccee6e04154c3aa283` |
| `priority_45` 录包 | `logs/m15_online/priority_45_bag/priority_45_bag_0.mcap` | `bb9aa74f5446e2ac20142db56055b1161a69f0f8ff98dd69b1c96df93003f910` |
| `full_135` 录包 | `logs/m15_online/full_135_bag/full_135_bag_0.mcap` | `c517435fbd3285c9b7defd7f2fc93e1c9187b57ada47924e00d9cd7869b791b7` |

1. **检查点**：`m14_candidate` 与 `m12_candidate_0p02_20261225`。`m5_los_pid_baseline` 为规则策略，无检查点。
2. **缺失项**：`full_135` 未生成 `full_135/m15_eval.json` 与 `full_135_align.json`，因此上表只列已留存的 `full_135` 录包。

## 4. 结果边界 {#m15-boundary}

| 类别 | 结论 |
| --- | --- |
| 判定口径 | 只逐项记录，不作总体验收判定【方案建议】 |
| 零扰动 | `calm_9` 与 M14 段 E 联机差值均为 `±0.0000 m`【本机实测】 |
| 优先扰动 | `priority_45` 完成 45/45，安全事件 0【本机实测】 |
| 完整批次 | `full_135` 未完成，结果文件未生成【本机实测】 |
| 波浪联机指标 | 尚未整理为评测指标【未验证】 |
| 模型边界 | 扰动只代表仿真模型；船体参数为占位值【未验证】 |
| 结项状态 | M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】 |

## 5. 后续 {#m15-next}

1. **结项**：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
2. **后续方向**：已留存录包整理及下一里程碑立项，由用户另行决定。


## 6. M5 ILOS v2 离线沙盒与 144 回合全量离线 A/B 对照 {#m15-m5-ilos-v2-offline-ab}

- **阶段定位**：针对 M15 `full_135` 在 M5 强横流处触发安全门禁的离线复盘，在隔离沙盒中对照原 M5 LOS 与 M5 ILOS v2。
- **性质**：盒上离线运动学仿真【盒上模拟】【盒上核对】。
- **门禁**：M8 安全壳与围栏参数零改动。
- **范围**：未重跑 `full_135` 联机，未启动训练，未改既有基线。
- **与前文的关系**：本节为追加记录。上方第 1–5 节的 M15 联机记录保持原样。

### 6.1 背景

| 项目 | 记录 |
| --- | --- |
| 联机停机点 | `m5_los_pid_baseline` / `current_heavy_left_beam` / `v2_sym104_goal_se` |
| 联机安全计数 | `safety=97` |
| 离线观察 | 普通 LOS 无横向误差积分项 |
| 离线横偏 | 左舷强横流下稳态偏到航线右侧约 `1.84 m` |
| 门禁处理 | 保持 M8 安全门禁与围栏阈值不变 |

**表下详单**

1. **联机事实**【本机实测】：`full_135` 在上述组合触发安全停机，未生成 `full_135/m15_eval.json`。M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
2. **离线复盘**【盒上模拟】：盒上没有 `full_135` 原始录包与联机评测 JSON。过程由 M13/M14 留存离线轨迹加内存复跑还原。左舷强横流 `0.20 m/s` 下，原 M5 LOS 在第 `504` 步（`50.4 s`）越过南侧围栏 `north = -5 m` 并锁入 `ESTOP`。
3. **口径差**【未验证】：联机记录的 `safety=97` 与离线同回合「围栏 1 次 + 急停 97 步」的计数口径差仍未核对。
4. **改进边界**【方案建议】：不放宽安全门禁；只在隔离沙盒中改 M5 规则基线，再做离线对照。

### 6.2 M5 ILOS v2 机制

| 机制 | 作用 |
| --- | --- |
| 横向误差积分补偿 | 用积分项补偿横流造成的稳态横偏 |
| 抗饱和限幅与冻结 | 积分上限 `y_int_max = 12 m`；饱和或 `ESTOP` 时冻结积分 |
| 末端回指 `terminal_return` | 沿航段进度 `s > L` 时，期望航向改为指向终点 |

**表下详单**

1. **积分参数**【盒上模拟】：`sigma = 0.25`，`y_int_max = 12.0 m`。
2. **退化一致性**【盒上核对】：`sigma = 0` 时与原 M5 LOS 逐位一致；关闭 `terminal_return` 时与 ILOS v1 逐位一致。
3. **末端问题**【盒上模拟】：90° 转弯强横流中，艇体可先贴近终点，再沿无限直线越过终点。越过终点后距离重新增大，`slow_radius` 反而抬高期望航速。`terminal_return` 只在 `s > L` 时启用，不按场景名分支。
4. **隔离**【盒上核对】：实现位于隔离沙盒，不写入既有平台基线。

### 6.3 144 回合全量离线 A/B 对照

- **评测集**：官方 `m13_disturb_suite_v1`，取 `boxsim_432` 中 `m5_los_pid_baseline`。
- **配对**：9 个用例 × 16 个官方扰动 = 144 个配对回合。
- **基线核对**：原 M5 LOS 复跑与留存 `m13_eval.json` 为 144/144 逐字段一致【盒上核对】。

| 指标 | 原 M5 LOS | M5 ILOS v2 |
| --- | ---: | ---: |
| 到达 | 104/144（72.2%） | 118/144（81.9%） |
| 安全停机 / 围栏越界 / ESTOP 回合 | 5 | 0 |
| ESTOP 总步数 | 423 | 0 |
| 最坏围栏余量 | -1.721 m | +1.080 m |
| 强横流到达 | 2/9 | 8/9 |
| 改善回合 | — | 14 |
| 结局退化回合 | — | 0 |

**表下详单**

1. **划分**【盒上模拟】：留出集到达 `41/48 → 43/48`；训练集到达 `63/96 → 75/96`。
2. **强扰动**【盒上模拟】：强横流到达 `2/9 → 8/9`，安全停机 `3 → 0`，ESTOP 步数 `317 → 0`。中等横流与强横风均由 `6/9` 到 `9/9`，安全停机均降为 `0`。
3. **改善构成**【盒上模拟】：改善 14 回合，其中 5 个由 `safety_stop` 变为 `arrived`，9 个由 `timeout_not_arrived` 变为 `arrived`。结局退化 0 回合。
4. **跟踪误差**【盒上模拟】：CTE RMSE 均值 `0.333 → 0.178 m`，P95 `1.670 → 0.851 m`。终点距离均值 `1.820 → 1.527 m`，P95 `4.847 → 3.488 m`。
5. **复现**【盒上核对】：两次全量运行的 `full_ab_rows.csv` SHA-256 均为 `a7a9184a37a33b1875bc13ab019107863d914153c96d37e2f40c7bc31abeb85a`。

![原 M5 LOS 与 M5 ILOS v2 的 144 回合全量离线 A/B 对照汇总]({{ '/assets/images/m15-ilos-20261229/04_full_offline_ab_summary.png' | relative_url }})

### 6.4 客观边界与备份

| 项目 | 记录 |
| --- | --- |
| 双方到达回合的 CTE RMSE | 68 个回合微升，最大增幅 `+0.032 m` |
| 强逆流到达 | 仍为 1/9 |
| 仍未到达 | ILOS v2 仍有 26 个超时回合 |
| 两次运行 CSV SHA-256 | `a7a9184a37a33b1875bc13ab019107863d914153c96d37e2f40c7bc31abeb85a` |
| 私有仓备份提交 | `d25a0d132576bcc4e35cd47c01979162500c610d` |
| 补充归档包 SHA-256 | `007596a993b2d10874ecf1e1f562dd397e3d8f1c78baaf8ea84a47580838d601` |
| 实艇、联机与 `full_135` 现场包 | 【未验证】 |

**表下详单**

1. **CTE RMSE 微升**【盒上模拟】：68 个双方都到达的回合中，ILOS v2 的 CTE RMSE 略高。最大增幅 `0.032 m`，出现在 `v2_turn_left90` + `wave_heavy_left_beam`（`0.106 m → 0.137 m`）。这些回合没有结局退化。中位数由 `0.079 m` 升到 `0.095 m`。
2. **强逆流**【盒上模拟】：`current_heavy_head_on` 仍为 `1/9` 到达，其余 8 回合超时。其余超时回合在原 LOS 下同样未到达。
3. **私有仓备份**【盒上核对】：`NingWangDMU/usv-platform-archive` 的 `main` 追加到 `d25a0d132576bcc4e35cd47c01979162500c610d`。补充包位于 `m15-ilos-sandbox/m15_ilos_v2_full_ab_archive.zip`，159,711 字节。既有 `m15_ilos_v2_sandbox_archive.zip` 的 SHA-256 仍为 `7c677595f12ba1e8c626666a47ad4cb02a3fcc2cee28e1112230f7f0e56a7444`。
4. **未验证边界**【未验证】：本对照不是实艇结果，也不是 `full_135` 联机复跑。实艇、联机与 `full_135` 现场包仍【未验证】。
5. **历史记录保持**：本节为追加记录，不改动上方第 1–5 节既有记录。

### 6.5 Ubuntu 真实 Unity + ROS 2 强横流联机实测（10/10 回合）【本机实测】 {#m15-m5-ilos-v2-online-ab}

- **记录日期**：2026-12-30，北京时间（Asia/Shanghai）。
- **结论**：强左舷横流 `current_heavy_left_beam` 下，M5 ILOS v2 到达 `5/5`，安全事件 `0`【本机实测】。
- **场景**：`Assets/Usv/Scenes/Usv_M15_Disturb.unity`，Ubuntu Unity + ROS 2 联机。
- **范围**：5 个用例 × 2 个控制器，共 10/10 回合；每回合 600 步；两批均未录包。
- **参数**：M5 ILOS v2 为 `sigma = 0.25`、`y_int_max = 12.0`、`terminal_return = True`。
- **编号说明**：既有 6.4「客观边界与备份」保持原样，本次联机记录顺延为 6.5。

| 指标 | 原 M5 LOS | M5 ILOS v2 |
| --- | ---: | ---: |
| 到达 | 1/5 | 5/5 |
| 安全停机 | 3/5 | 0/5 |
| 超时未到达 | 1/5 | 0/5 |
| 安全事件 | 317 | 0 |
| 最坏围栏余量 | -1.699 m | +1.060 m |

| 用例 | 原 M5 LOS 结局 | M5 ILOS v2 结局 |
| --- | --- | --- |
| `v2_sym104_goal_se` | `safety_stop` | `arrived` |
| `v2_sym105_goal_ne` | `arrived` | `arrived` |
| `v2_west_start_ne` | `timeout_not_arrived` | `arrived` |
| `v2_turn_left90` | `safety_stop` | `arrived` |
| `v2_turn_right90` | `safety_stop` | `arrived` |

**表下详单**

#### 6.5.1 第一批：3 个 M15 留出用例 {#m15-m5-ilos-v2-online-ab-batch1}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/20261230_005934/`。
- **时间**：报告生成于 2026-12-30 01:01:30 北京时间（Asia/Shanghai）；完成 6/6 回合。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_sym104_goal_se`**【本机实测】：
  - 结局：`safety_stop` → `arrived`；此用例为原 `full_135` 停机点。
  - 安全事件：`97`（越界 `1` 次 + ESTOP `96` 步）→ `0`。
  - 终点距离：`3.783 m` → `0.931 m`。
  - CTE RMSE：`1.901 m` → `0.894 m`。
  - 最小围栏余量：`-1.699 m` → `+1.060 m`。
- **`v2_sym105_goal_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.978 m` → `1.527 m`。
  - CTE RMSE：`1.681 m` → `0.858 m`。
  - 最小围栏余量：`+1.506 m` → `+1.538 m`。
- **`v2_west_start_ne`**【本机实测】：
  - 结局：`timeout_not_arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`2.030 m` → `1.151 m`。
  - CTE RMSE：`1.659 m` → `0.836 m`。
  - 最小围栏余量：两者均为 `+2.000 m`。

#### 6.5.2 第二批：2 个 90° 转弯用例 {#m15-m5-ilos-v2-online-ab-batch2}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/turn90_20261230_012552/`。
- **时间**：报告生成于 2026-12-30 01:27:09 北京时间（Asia/Shanghai）；完成 4/4 回合。
- **用例划分**：2 个用例均为训练用例，不属于 M15 留出集。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_turn_left90`**【本机实测】：
  - 结局：`safety_stop` → `arrived`。
  - 安全事件：`141`（越界 `1` 次 + ESTOP `140` 步）→ `0`。
  - 终点距离：`5.707 m` → `0.614 m`。
  - CTE RMSE：`2.186 m` → `1.021 m`。
  - 最小围栏余量：`-0.457 m` → `+2.628 m`。
- **`v2_turn_right90`**【本机实测】：
  - 结局：`safety_stop` → `arrived`。
  - 安全事件：`79`（越界 `1` 次 + ESTOP `78` 步）→ `0`。
  - 终点距离：`4.767 m` → `0.624 m`。
  - CTE RMSE：`1.830 m` → `0.924 m`。
  - 最小围栏余量：`-0.437 m` → `+2.647 m`。

#### 6.5.3 计数核对、备份与验证边界 {#m15-m5-ilos-v2-online-ab-boundary}

- **安全计数核实**【本机实测】：原 M5 LOS 在 `v2_sym104_goal_se` 的联机 `safety=97` = 越界 `1` 次 + ESTOP `96` 步；总数与 6.1 节的 M15 历史记录一致。
- **与离线计数的差异**【盒上核对】：此前盒上离线同回合为越界 `1` 次 + ESTOP `97` 步，共 `98`。
- **安全事件口径**：安全事件 = 越界次数 + ESTOP 步数；两批原 M5 LOS 合计 `97 + 141 + 79 = 317`。
- **联机与离线余量**【本机实测】【盒上模拟】：第一批最坏围栏余量差异仅约 `0.02 m`。
  - M5 ILOS v2：离线 `+1.080 m`，联机 `+1.060 m`，差 `0.020 m`。
  - 原 M5 LOS：离线 `-1.721 m`，联机 `-1.699 m`，差 `0.022 m`。
  - 全部 10 回合结局与既有全量离线对照一致，10/10 ok【盒上核对】；逐回合余量最大差异为 `0.037 m`（第二批 `v2_turn_left90` 原 M5 LOS）。
- **安全门禁**【本机实测】：M8 安全门禁与围栏沿用既有配置，零改动；10/10 回合后复位均为已完成。
- **隔离脚本**：`$HOME/usv-projects/usv-platform/sandbox/m5_ilos_v2_online_ab/run_m5_ilos_v2_online_ab.py`。
- **私有仓备份**【盒上核对】：`NingWangDMU/usv-platform-archive` 的 `main` 提交为 `0fc1465976a51764db3e30c2c400da6f3f95d1e6`。
  - 目录：`m15-ilos-sandbox/online_ab/`。
  - 只读补充包：`m15_ilos_v2_online_ab_archive.zip`。
  - 补充包 SHA-256：`a7dc668c1ab56c544d2a9474acf6855784d88be58728a7c2ec54e67d5628652e`。
- **验证边界**【未验证】：本次仅覆盖 `current_heavy_left_beam` 下的 5 个用例；未重跑 `full_135` 联机；实艇仍【未验证】。
- **历史记录保持**：6.1–6.4 节保持原样，其中关于联机【未验证】的表述属于当时的离线记录；本节补充说明上述 10 回合的联机结果。

### 6.6 扩展联机对照：强横流全 9 用例与中等横流 / 强横风关键用例（新增 20/20 回合，累计 30/30）【本机实测】 {#m15-m5-ilos-v2-online-ab-ext20}

- **记录日期**：2026-12-30，北京时间（Asia/Shanghai）。
- **结论**：累计 5 批 15 组配对中，M5 ILOS v2 到达 `14/15`，安全停机 `0/15`，安全事件 `0`；原 M5 LOS 到达 `2/15`，安全停机 `5/15`，安全事件 `422`【本机实测】。
- **场景**：`Assets/Usv/Scenes/Usv_M15_Disturb.unity`，Ubuntu Unity + ROS 2 联机。
- **范围**：新增 3 批共 20/20 回合；叠加 6.5 节两批，累计 5 批 15 组配对共 30/30 回合；每回合 600 步；均未录包。
- **参数**：M5 ILOS v2 为 `sigma = 0.25`、`y_int_max = 12.0`、`terminal_return = True`。
- **历史保持**：第 1–6.5 节及页尾原有元数据保持原样；本节只追加本轮扩展联机记录。

| 指标 | 原 M5 LOS | M5 ILOS v2 |
| --- | ---: | ---: |
| 到达 | 2/15 | 14/15 |
| 安全停机 | 5/15 | 0/15 |
| 超时未到达 | 8/15 | 1/15 |
| 安全事件 | 422 | 0 |
| 最坏围栏余量 | -1.699 m | +1.060 m |

| 扰动 | 用例 | 原 M5 LOS 结局 | M5 ILOS v2 结局 |
| --- | --- | --- | --- |
| `current_heavy_left_beam` | `v2_seed104_goal_ne` | `timeout_not_arrived` | `arrived` |
| `current_heavy_left_beam` | `v2_seed105_goal_se` | `arrived` | `arrived` |
| `current_heavy_left_beam` | `v2_turn_about180` | `timeout_not_arrived` | `arrived` |
| `current_heavy_left_beam` | `v2_anchor_origin` | `timeout_not_arrived` | `timeout_not_arrived` |
| `current_medium_left_beam` | `v2_turn_left90` | `safety_stop` | `arrived` |
| `current_medium_left_beam` | `v2_turn_right90` | `timeout_not_arrived` | `arrived` |
| `current_medium_left_beam` | `v2_anchor_origin` | `timeout_not_arrived` | `arrived` |
| `wind_heavy_left_beam` | `v2_turn_left90` | `safety_stop` | `arrived` |
| `wind_heavy_left_beam` | `v2_turn_right90` | `timeout_not_arrived` | `arrived` |
| `wind_heavy_left_beam` | `v2_anchor_origin` | `timeout_not_arrived` | `arrived` |

**表下详单**

#### 6.6.1 第三批：强横流剩余 4 个训练用例（8/8 回合） {#m15-m5-ilos-v2-online-ab-ext20-batch3}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/rest4_20261230_105503/`。
- **时间**：报告生成于 2026-12-30 10:57:31 北京时间（Asia/Shanghai）；完成 8/8 回合。
- **扰动**：`current_heavy_left_beam`。
- **本批汇总**【本机实测】：
  - M5 ILOS v2：到达 `3/4`，安全事件 `0`，最坏围栏余量 `+1.983 m`。
  - 原 M5 LOS：到达 `1/4`，安全事件 `0`，最坏围栏余量 `+0.333 m`。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_seed104_goal_ne`**【本机实测】：
  - 结局：`timeout_not_arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`2.048 m` → `1.151 m`。
  - CTE RMSE：`1.697 m` → `0.867 m`。
  - 最小围栏余量：`+1.984 m` → `+1.983 m`。
- **`v2_seed105_goal_se`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.981 m` → `1.788 m`。
  - CTE RMSE：`1.672 m` → `0.854 m`。
  - 最小围栏余量：`+0.333 m` → `+2.761 m`。
- **`v2_turn_about180`**【本机实测】：
  - 结局：`timeout_not_arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`2.231 m` → `0.672 m`。
  - CTE RMSE：`1.671 m` → `0.814 m`。
  - 最小围栏余量：`+4.186 m` → `+5.641 m`。
- **`v2_anchor_origin`**【本机实测】：
  - 结局：`timeout_not_arrived` → `timeout_not_arrived`；安全事件均为 `0`。
  - 终点距离：`2.124 m` → `2.428 m`。双方均超时未到达，v2 终点距离更大，此客观边界按原样记录。
  - CTE RMSE：`1.674 m` → `0.857 m`。
  - 最小围栏余量：`+3.119 m` → `+3.523 m`。
- **强横流全 9 用例合并**【本机实测】：6.5 节两批与本批合计 18/18 回合。
  - M5 ILOS v2：到达 `8/9`，安全停机 `0/9`，安全事件 `0`，最坏围栏余量 `+1.060 m`。
  - 原 M5 LOS：到达 `2/9`，安全停机 `3/9`，安全事件 `317`，最坏围栏余量 `-1.699 m`。

#### 6.6.2 第四批与第五批：中等横流与强横风关键用例（12/12 回合） {#m15-m5-ilos-v2-online-ab-ext20-batch45}

- **第四批日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/med_beam_key3_20261230_110210/`。
  - 扰动：`current_medium_left_beam`。
  - 时间：报告生成于 2026-12-30 11:04:03 北京时间（Asia/Shanghai）；完成 6/6 回合。
  - M5 ILOS v2：到达 `3/3`，安全事件 `0`，最坏围栏余量 `+2.753 m`。
  - 原 M5 LOS：到达 `0/3`，安全停机 `1/3`，安全事件 `54`（越界 `1` 次 + ESTOP `53` 步），最坏围栏余量 `-0.431 m`。
- **第四批逐用例**【本机实测】：
  - `v2_turn_left90`：`safety_stop`（`54` 事件）→ `arrived`（`0` 事件）；终点距离 `3.821 m` → `0.300 m`；CTE RMSE `1.119 m` → `0.506 m`；最小围栏余量 `-0.431 m` → `+2.753 m`。
  - `v2_turn_right90`：`timeout_not_arrived` → `arrived`；终点距离 `2.970 m` → `0.339 m`；CTE RMSE `1.013 m` → `0.454 m`；最小围栏余量 `+0.382 m` → `+2.753 m`。
  - `v2_anchor_origin`：`timeout_not_arrived` → `arrived`；终点距离 `2.076 m` → `1.892 m`；CTE RMSE `0.870 m` → `0.380 m`；最小围栏余量 `+4.023 m` → `+4.256 m`。
- **第五批日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/wind_heavy_key3_20261230_110403/`。
  - 扰动：`wind_heavy_left_beam`。
  - 时间：报告生成于 2026-12-30 11:05:56 北京时间（Asia/Shanghai）；完成 6/6 回合。
  - M5 ILOS v2：到达 `3/3`，安全事件 `0`，最坏围栏余量 `+2.747 m`。
  - 原 M5 LOS：到达 `0/3`，安全停机 `1/3`，安全事件 `51`（越界 `1` 次 + ESTOP `50` 步），最坏围栏余量 `-0.420 m`。
- **第五批逐用例**【本机实测】：
  - `v2_turn_left90`：`safety_stop`（`51` 事件）→ `arrived`（`0` 事件）；终点距离 `3.780 m` → `0.281 m`；CTE RMSE `1.091 m` → `0.494 m`；最小围栏余量 `-0.420 m` → `+2.747 m`。
  - `v2_turn_right90`：`timeout_not_arrived` → `arrived`；终点距离 `2.870 m` → `0.347 m`；CTE RMSE `0.988 m` → `0.445 m`；最小围栏余量 `+0.488 m` → `+2.748 m`。
  - `v2_anchor_origin`：`timeout_not_arrived` → `arrived`；终点距离 `2.084 m` → `1.933 m`；CTE RMSE `0.845 m` → `0.368 m`；最小围栏余量 `+4.050 m` → `+4.280 m`。
- **离线安全停机组合**【本机实测】【盒上核对】：144 回合离线对照中，原 M5 LOS 的 `safety_stop` 共 5 个组合，现已 5/5 在 Ubuntu 真实 Unity + ROS 2 联机下逐一核实。
  - `current_heavy_left_beam` + `v2_sym104_goal_se`。
  - `current_heavy_left_beam` + `v2_turn_left90`。
  - `current_heavy_left_beam` + `v2_turn_right90`。
  - `current_medium_left_beam` + `v2_turn_left90`。
  - `wind_heavy_left_beam` + `v2_turn_left90`。

#### 6.6.3 离线一致性、私有仓备份与验证边界 {#m15-m5-ilos-v2-online-ab-ext20-boundary}

- **结局一致性**【盒上核对】：累计 30/30 回合的联机结局与 144 回合离线对照逐项一致，30/30 ok。
- **安全门禁**【本机实测】：M8 安全门禁与围栏沿用既有配置，零改动；新增 20/20 回合后复位均为已完成。
- **私有仓备份**【盒上核对】：`NingWangDMU/usv-platform-archive` 的 `main` 提交为 `dcd9092b7a3e9a99c7699754f8d0a723f50be22d`。
  - 目录：`m15-ilos-sandbox/online_ab_ext20/`。
  - 只读补充包：`m15_ilos_v2_online_ab_ext20_archive.zip`，12,351 字节。
  - 补充包 SHA-256：`bcb334742adf5b6f2053beadc53067097e8808b00b028a797a14ced982892183`。
  - 9 个日志文件的 SHA-256 见同目录 `SHA256SUMS.txt`，与 Ubuntu 原文件一致，9/9 ok。
- **验证边界**【未验证】：本轮新增覆盖强横流剩余 4 个训练用例，以及中等横流、强横风各 3 个关键用例；其余扰动组合未做联机对照；未重跑 `full_135` 联机；实艇仍【未验证】。
- **历史记录保持**：第 1–6.5 节及页尾原有元数据保持原样；其中关于其余扰动联机【未验证】的表述，由本节补充上述新增 20 回合的联机结果。

### 6.7 零扰动与强浪留出用例联机无退化抽检（12/12 回合，累计 42/42）【本机实测】 {#m15-m5-ilos-v2-online-ab-calm-wave}

- **记录日期**：2026-12-30，北京时间（Asia/Shanghai）。
- **结论**：零扰动 `none` 与强浪 `wave_heavy_left_beam` 下，3 个 M15 留出用例双方均为 `6/6` 到达，安全事件均为 `0`，无结局退化；M5 ILOS v2 的 CTE RMSE 比原 M5 LOS 略高约 `0.001–0.014 m`【本机实测】。
- **场景**：`Assets/Usv/Scenes/Usv_M15_Disturb.unity`，Ubuntu Unity + ROS 2 联机。
- **范围**：新增 2 批共 12/12 回合；叠加此前 5 批，累计 7 批 21 组配对共 42/42 回合；每回合 600 步；均未录包。
- **参数**：M5 ILOS v2 为 `sigma = 0.25`、`y_int_max = 12.0`、`terminal_return = True`。
- **历史保持**：第 1–6.6 节及页尾原有元数据保持原样；本节只追加本轮抽检记录。

| 指标 | 原 M5 LOS | M5 ILOS v2 |
| --- | ---: | ---: |
| 到达 | 8/21 | 20/21 |
| 安全停机 | 5/21 | 0/21 |
| 超时未到达 | 8/21 | 1/21 |
| 安全事件 | 422 | 0 |
| 最坏围栏余量 | -1.699 m | +1.060 m |

| 扰动 | 用例 | 原 M5 LOS 结局 | M5 ILOS v2 结局 |
| --- | --- | --- | --- |
| `none` | `v2_sym104_goal_se` | `arrived` | `arrived` |
| `none` | `v2_sym105_goal_ne` | `arrived` | `arrived` |
| `none` | `v2_west_start_ne` | `arrived` | `arrived` |
| `wave_heavy_left_beam` | `v2_sym104_goal_se` | `arrived` | `arrived` |
| `wave_heavy_left_beam` | `v2_sym105_goal_ne` | `arrived` | `arrived` |
| `wave_heavy_left_beam` | `v2_west_start_ne` | `arrived` | `arrived` |

**表下详单**

#### 6.7.1 第六批：零扰动 3 个 M15 留出用例（6/6 回合） {#m15-m5-ilos-v2-online-ab-calm-wave-batch6}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/calm_heldout3_20261230_171208/`。
- **时间**：报告生成于 2026-12-30 17:13:58 北京时间（Asia/Shanghai）；完成 6/6 回合。
- **扰动**：`none`。
- **本批汇总**【本机实测】：双方均为到达 `3/3`，安全事件均为 `0`，最坏围栏余量均为 `+2.000 m`。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_sym104_goal_se`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：两者均为 `0.346 m`。
  - CTE RMSE：`0.020 m` → `0.024 m`。
  - 最小围栏余量：`+2.136 m` → `+2.132 m`。
- **`v2_sym105_goal_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：两者均为 `1.693 m`。
  - CTE RMSE：`0.005 m` → `0.006 m`。
  - 最小围栏余量：两者均为 `+2.000 m`。
- **`v2_west_start_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.376 m` → `1.380 m`。
  - CTE RMSE：`0.071 m` → `0.085 m`。
  - 最小围栏余量：两者均为 `+2.000 m`。

#### 6.7.2 第七批：强浪 3 个 M15 留出用例（6/6 回合） {#m15-m5-ilos-v2-online-ab-calm-wave-batch7}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/wave_heavy_heldout3_20261230_171358/`。
- **时间**：报告生成于 2026-12-30 17:15:51 北京时间（Asia/Shanghai）；完成 6/6 回合。
- **扰动**：`wave_heavy_left_beam`。
- **本批汇总**【本机实测】：双方均为到达 `3/3`，安全事件均为 `0`，最坏围栏余量均为 `+2.000 m`。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_sym104_goal_se`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`0.342 m` → `0.343 m`。
  - CTE RMSE：`0.046 m` → `0.053 m`。
  - 最小围栏余量：`+2.112 m` → `+2.104 m`。
- **`v2_sym105_goal_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.682 m` → `1.683 m`。
  - CTE RMSE：`0.033 m` → `0.036 m`。
  - 最小围栏余量：两者均为 `+2.000 m`。
- **`v2_west_start_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.386 m` → `1.388 m`。
  - CTE RMSE：`0.051 m` → `0.060 m`。
  - 最小围栏余量：两者均为 `+2.000 m`。

#### 6.7.3 离线一致性、私有仓备份与验证边界 {#m15-m5-ilos-v2-online-ab-calm-wave-boundary}

- **结局一致性**【盒上核对】：本轮 12/12 回合的联机结局与 144 回合离线对照逐项一致，12/12 ok；累计 42/42 回合结局亦与离线对照一致，42/42 ok。
- **CTE RMSE**【本机实测】：6 组配对中，M5 ILOS v2 的 CTE RMSE 均略高于原 M5 LOS，差值约 `0.001–0.014 m`；结局均为双方到达，无结局退化。
- **安全门禁**【本机实测】：M8 安全门禁与围栏沿用既有配置，零改动；新增 12/12 回合后复位均为已完成。
- **私有仓备份**【盒上核对】：`NingWangDMU/usv-platform-archive` 的 `main` 提交为 `b5676321dab48ba7472e5c863808e53f26fbcfc0`。
  - 目录：`m15-ilos-sandbox/online_ab_calm_wave/`。
  - 只读补充包：`m15_ilos_v2_online_ab_calm_wave_archive.zip`，7,700 字节。
  - 补充包 SHA-256：`37a4178d49dce08afbb173af32cbde5e02768383fa4e1b45cb684fd67a6d2afc`。
  - 6 个日志文件的 SHA-256 见同目录 `SHA256SUMS.txt`，与 Ubuntu 原文件一致，6/6 ok。
- **验证边界**【未验证】：本轮新增覆盖零扰动与强浪下的 3 个 M15 留出用例；其余未测扰动组合未做联机对照；未重跑 `full_135` 联机；实艇仍【未验证】。
- **历史记录保持**：第 1–6.6 节及页尾原有元数据保持原样；其中关于其余扰动联机【未验证】的表述，由本节补充上述新增 12 回合的联机结果。

### 6.8 强逆流留出用例联机抽检（6/6 回合，累计 48/48）【本机实测】 {#m15-m5-ilos-v2-online-ab-head-on}

- **记录日期**：2026-12-30，北京时间（Asia/Shanghai）。
- **结论**：强逆流 `current_heavy_head_on` 下，3 个 M15 留出用例双方均为 `0/3` 到达，6/6 回合超时未到达，安全事件均为 `0`；此为强逆流下双方均超时的已知边界，不是改善回合【本机实测】。
- **场景**：`Assets/Usv/Scenes/Usv_M15_Disturb.unity`，Ubuntu Unity + ROS 2 联机。
- **范围**：新增 1 批共 6/6 回合；叠加此前 7 批，累计 8 批 24 组配对共 48/48 回合；每回合 600 步；均未录包。
- **参数**：M5 ILOS v2 为 `sigma = 0.25`、`y_int_max = 12.0`、`terminal_return = True`。
- **历史保持**：第 1–6.7 节及页尾原有元数据保持原样；本节只追加本轮抽检记录。

| 指标 | 原 M5 LOS | M5 ILOS v2 |
| --- | ---: | ---: |
| 到达 | 8/24 | 20/24 |
| 安全停机 | 5/24 | 0/24 |
| 超时未到达 | 11/24 | 4/24 |
| 安全事件 | 422 | 0 |
| 最坏围栏余量 | -1.699 m | +1.060 m |

| 扰动 | 用例 | 原 M5 LOS 结局 | M5 ILOS v2 结局 |
| --- | --- | --- | --- |
| `current_heavy_head_on` | `v2_sym104_goal_se` | `timeout_not_arrived` | `timeout_not_arrived` |
| `current_heavy_head_on` | `v2_sym105_goal_ne` | `timeout_not_arrived` | `timeout_not_arrived` |
| `current_heavy_head_on` | `v2_west_start_ne` | `timeout_not_arrived` | `timeout_not_arrived` |

**表下详单**

#### 6.8.1 第八批：强逆流 3 个 M15 留出用例（6/6 回合） {#m15-m5-ilos-v2-online-ab-head-on-batch8}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/head_on_heavy_heldout3_20261230_174900/`。
- **时间**：运行于 2026-12-30 17:49:00–17:50:52 北京时间（Asia/Shanghai）；报告生成于 2026-12-30 17:50:52 北京时间（Asia/Shanghai）；完成 6/6 回合。
- **扰动**：`current_heavy_head_on`。
- **本批汇总**【本机实测】：双方均为到达 `0/3`、超时未到达 `3/3`，安全事件均为 `0`；最坏围栏余量为原 M5 LOS `+1.761 m`、M5 ILOS v2 `+1.762 m`。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_sym104_goal_se`**【本机实测】：
  - 结局：`timeout_not_arrived` → `timeout_not_arrived`；安全事件均为 `0`。
  - 终点距离：`4.894 m` → `4.900 m`。
  - CTE RMSE：`0.021 m` → `0.025 m`。
  - 最小围栏余量：两者均为 `+3.928 m`。
- **`v2_sym105_goal_ne`**【本机实测】：
  - 结局：`timeout_not_arrived` → `timeout_not_arrived`；安全事件均为 `0`。
  - 终点距离：`8.487 m` → `8.488 m`。
  - CTE RMSE：`0.005 m` → `0.006 m`。
  - 最小围栏余量：两者均为 `+1.997 m`。
- **`v2_west_start_ne`**【本机实测】：
  - 结局：`timeout_not_arrived` → `timeout_not_arrived`；安全事件均为 `0`。
  - 终点距离：`8.357 m` → `8.363 m`。
  - CTE RMSE：`0.065 m` → `0.078 m`。
  - 最小围栏余量：`+1.761 m` → `+1.762 m`。
- **已知边界**【本机实测】：3 组用例中，M5 ILOS v2 的终点距离与 CTE RMSE 均略大于原 M5 LOS；双方均超时未到达，无改善回合，也无结局退化。

#### 6.8.2 离线一致性、私有仓备份与验证边界 {#m15-m5-ilos-v2-online-ab-head-on-boundary}

- **结局一致性**【盒上核对】：本轮 6/6 回合的联机结局与 144 回合离线对照逐项一致，6/6 ok；累计 48/48 回合结局亦与离线对照一致，48/48 ok。
- **离线背景**【盒上模拟】：6.4 节记录强逆流 `current_heavy_head_on` 下双方均仅 `1/9` 到达，其余 8 回合超时。
- **累计统计**【盒上核对】：累计表由全部 8 批的 `ab_rows.csv` 复核，累计数值一致，8/8 ok。
- **安全门禁**【本机实测】：M8 安全门禁与围栏沿用既有配置，零改动；新增 6/6 回合后复位均为已完成。
- **私有仓备份**【盒上核对】：`NingWangDMU/usv-platform-archive` 的 `main` 提交为 `a0be2905c1dbaa56a6d22fc670088a4ec987ef87`。
  - 目录：`m15-ilos-sandbox/online_ab_head_on/`。
  - 只读补充包：`m15_ilos_v2_online_ab_head_on_archive.zip`，4,173 字节。
  - 补充包 SHA-256：`3ea00dacbabfa603089d1b65a89140c8676ef336f115dac70ea7bb88abb2e270`。
  - 3 个日志文件的 SHA-256 见同目录 `SHA256SUMS.txt`，与 Ubuntu 原文件一致，3/3 ok。
- **验证边界**【未验证】：本轮新增仅覆盖强逆流下的 3 个 M15 留出用例；强逆流下其余用例及其他未测扰动组合未做联机对照；未重跑 `full_135` 联机；实艇仍【未验证】。
- **历史记录保持**：第 1–6.7 节及页尾原有元数据保持原样；其中关于其余扰动联机【未验证】的表述，由本节补充上述新增 6 回合的联机结果。

### 6.9 中等横流与强横风留出用例联机抽检（12/12 回合，累计 60/60）【本机实测】 {#m15-m5-ilos-v2-online-ab-med-wind-heldout}

- **记录日期**：2026-12-30，北京时间（Asia/Shanghai）。
- **结论**：中等横流 `current_medium_left_beam` 与强横风 `wind_heavy_left_beam` 下，3 个 M15 留出用例双方均为 `6/6` 到达，安全事件均为 `0`，无结局退化；M5 ILOS v2 的终点距离与 CTE RMSE 均小于原 M5 LOS【本机实测】。
- **场景**：`Assets/Usv/Scenes/Usv_M15_Disturb.unity`，Ubuntu Unity + ROS 2 联机。
- **范围**：新增 2 批共 12/12 回合；叠加此前 8 批，累计 10 批 30 组配对共 60/60 回合；每回合 600 步；均未录包。
- **参数**：M5 ILOS v2 为 `sigma = 0.25`、`y_int_max = 12.0`、`terminal_return = True`。
- **历史保持**：第 1–6.8 节及页尾原有元数据保持原样；本节只追加本轮抽检记录。

| 指标 | 原 M5 LOS | M5 ILOS v2 |
| --- | ---: | ---: |
| 到达 | 14/30 | 26/30 |
| 安全停机 | 5/30 | 0/30 |
| 超时未到达 | 11/30 | 4/30 |
| 安全事件 | 422 | 0 |
| 最坏围栏余量 | -1.699 m | +1.060 m |

| 扰动 | 用例 | 原 M5 LOS 结局 | M5 ILOS v2 结局 |
| --- | --- | --- | --- |
| `current_medium_left_beam` | `v2_sym104_goal_se` | `arrived` | `arrived` |
| `current_medium_left_beam` | `v2_sym105_goal_ne` | `arrived` | `arrived` |
| `current_medium_left_beam` | `v2_west_start_ne` | `arrived` | `arrived` |
| `wind_heavy_left_beam` | `v2_sym104_goal_se` | `arrived` | `arrived` |
| `wind_heavy_left_beam` | `v2_sym105_goal_ne` | `arrived` | `arrived` |
| `wind_heavy_left_beam` | `v2_west_start_ne` | `arrived` | `arrived` |

**表下详单**

#### 6.9.1 第九批：中等横流 3 个 M15 留出用例（6/6 回合） {#m15-m5-ilos-v2-online-ab-med-wind-heldout-batch9}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/med_beam_heldout3_20261230_184714/`。
- **时间**：运行于 2026-12-30 18:47:14–18:49:05 北京时间（Asia/Shanghai）；报告生成于 2026-12-30 18:49:05 北京时间（Asia/Shanghai）；完成 6/6 回合。
- **扰动**：`current_medium_left_beam`。
- **本批汇总**【本机实测】：双方均为到达 `3/3`，安全事件均为 `0`；最坏围栏余量为原 M5 LOS `+0.283 m`、M5 ILOS v2 `+1.338 m`。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_sym104_goal_se`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.740 m` → `0.683 m`。
  - CTE RMSE：`0.962 m` → `0.419 m`。
  - 最小围栏余量：`+0.283 m` → `+1.338 m`。
- **`v2_sym105_goal_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.517 m` → `1.221 m`。
  - CTE RMSE：`0.875 m` → `0.381 m`。
  - 最小围栏余量：两者均为 `+1.990 m`。
- **`v2_west_start_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.379 m` → `0.990 m`。
  - CTE RMSE：`0.854 m` → `0.368 m`。
  - 最小围栏余量：两者均为 `+2.000 m`。

#### 6.9.2 第十批：强横风 3 个 M15 留出用例（6/6 回合） {#m15-m5-ilos-v2-online-ab-med-wind-heldout-batch10}

- **日志**【本机实测】：`$HOME/usv-projects/usv-platform/logs/m15_ilos_v2_online_ab/wind_heavy_heldout3_20261230_184905/`。
- **时间**：运行于 2026-12-30 18:49:05–18:50:57 北京时间（Asia/Shanghai）；报告生成于 2026-12-30 18:50:57 北京时间（Asia/Shanghai）；完成 6/6 回合。
- **扰动**：`wind_heavy_left_beam`。
- **本批汇总**【本机实测】：双方均为到达 `3/3`，安全事件均为 `0`；最坏围栏余量为原 M5 LOS `+0.334 m`、M5 ILOS v2 `+1.495 m`。
- **变化方向**：以下箭头均表示原 M5 LOS 到 M5 ILOS v2。
- **`v2_sym104_goal_se`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.683 m` → `0.575 m`。
  - CTE RMSE：`0.936 m` → `0.398 m`。
  - 最小围栏余量：`+0.334 m` → `+1.495 m`。
- **`v2_sym105_goal_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.515 m` → `1.238 m`。
  - CTE RMSE：`0.850 m` → `0.368 m`。
  - 最小围栏余量：两者均为 `+1.994 m`。
- **`v2_west_start_ne`**【本机实测】：
  - 结局：`arrived` → `arrived`；安全事件均为 `0`。
  - 终点距离：`1.372 m` → `1.007 m`。
  - CTE RMSE：`0.829 m` → `0.356 m`。
  - 最小围栏余量：两者均为 `+2.000 m`。

#### 6.9.3 离线一致性、私有仓备份与验证边界 {#m15-m5-ilos-v2-online-ab-med-wind-heldout-boundary}

- **结局一致性**【盒上核对】：本轮 12/12 回合的联机结局与 144 回合离线对照逐项一致，12/12 ok；累计 60/60 回合结局亦与离线对照一致，60/60 ok。
- **累计统计**【盒上核对】：累计表由全部 10 批原始 `ab_rows.csv` 重新汇总核对，10/10 ok。
- **安全门禁**【本机实测】：M8 安全门禁与围栏沿用既有配置，零改动；新增 12/12 回合后复位均为已完成。
- **私有仓备份**【盒上核对】：`NingWangDMU/usv-platform-archive` 的 `main` 提交为 `da8638af0a8a0da7b6b953b1b193dbea2f18640d`。
  - 目录：`m15-ilos-sandbox/online_ab_med_beam_wind_heldout/`。
  - 只读补充包：`m15_ilos_v2_online_ab_med_beam_wind_heldout_archive.zip`，8,218 字节。
  - 补充包 SHA-256：`a6d2a1c33539d8d0e9c665ccd20b14f0ccabb12a64b6af687e3844e3f474415c`。
  - 6 个日志文件的 SHA-256 见同目录 `SHA256SUMS.txt`，与 Ubuntu 原文件一致，6/6 ok。
- **验证边界**【未验证】：本轮新增覆盖中等横流与强横风下的 3 个 M15 留出用例；其余未测扰动组合未做联机对照；未重跑 `full_135` 联机；实艇仍【未验证】。
- **历史记录保持**：第 1–6.8 节及页尾原有元数据保持原样；其中关于其余扰动联机【未验证】的表述，由本节补充上述新增 12 回合的联机结果。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-25，北京时间（Asia/Shanghai，UTC+8）<br>
· **状态**：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
