---
title: M15 联机扰动注入与扰动下联机验证记录
parent: 运行与验收
nav_order: 19
last_modified_date: 2026-12-25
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

{: .metadata }
**页面元数据**：文档整理日期 2026-12-25，北京时间（Asia/Shanghai，UTC+8）<br>
· **状态**：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
