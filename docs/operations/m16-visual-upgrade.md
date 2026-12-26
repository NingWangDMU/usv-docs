---
title: M16 独立场景副本可视化升级记录
parent: 运行与验收
nav_order: 20
last_modified_date: 2026-12-26
description: M16「独立场景副本可视化升级」记录：独立场景副本 Usv_M16_Visual.unity 的 HDRP 水面、天空与船体视觉升级，段 D 三视角 Play 截图，段 E calm_9 零扰动回归与耗时对比，以及停服后只读核对。结项完成。
---

# M16 独立场景副本可视化升级记录
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .note }
> **本页性质**：M16「独立场景副本可视化升级」结项完成【本机实测】【用户确认】。
>
> - 立项：2026-12-25 15:42 北京时间，选定方向为「独立场景副本可视化升级」【用户确认】。
> - 段 A 锁定：2026-12-25 16:23 北京时间【用户确认】。
> - 段 D 三视角截图：2026-12-26 14:32–14:35 北京时间【本机实测】【用户确认】。
> - 段 E `calm_9`：2026-12-26 14:45–15:00 北京时间完成两组回归；三方对比于 2026-12-26 21:02 北京时间完成【本机实测】。
> - 段 E 停服后只读核对：2026-12-26 21:09:20 北京时间，`M16_SEG_E_STOP_CHECK=OK`【本机实测】。
> - 前序记录见 [M15 联机扰动注入与扰动下联机验证记录]({% link docs/operations/m15-online-disturb.md %})。
> - 上游结项口径保持不变：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。

## 一行结论 {#m16-summary}

**M16 只在独立场景副本 `Usv_M16_Visual.unity` 上完成可视化升级；段 E 零扰动 `calm_9` 显示视觉升级未引入超出 `0.02 m` 门槛的物理与控制偏差**【本机实测】【用户确认】。

- **场景副本**：`unity/usv-sim/Assets/Usv/Scenes/Usv_M16_Visual.unity`，SHA-256 `de346bade2efca754911c728251c02902c35aeb8dd6e121f7b859e2c3954a065`，`added_count=11`，`stripped_count=0`【本机实测】。
- **隔离与单测**：Unity EditMode `M16VisualIsolationTests` 为 `8/8 ok`（T1–T8）；Python `test_m16_unit.py` 为 `11/11 ok`（0 skipped）；38 项受保护基线为 `38/38 ok`【本机实测】。
- **段 D**：三视角真实 Play 截图（`follow` / `topdown` / `closeup`）已由用户接受【用户确认】。
- **段 E**：E1 与 E2 均为 9/9 回合、到达率 `100.0%`、`safety=0`、录包 `27009/27009`；E2 相对 E1 耗时增加 `+19.357 s`（`+13.05%`）【本机实测】。

- **工程根目录**：下文路径相对 `$HOME/usv-projects/usv-platform/`。
- **本页状态**：结项完成【本机实测】【用户确认】。

## 1. 范围与场景副本 {#m16-scope}

| 项目 | 记录 |
| --- | --- |
| 里程碑 | M16「独立场景副本可视化升级」 |
| 目标副本 | `unity/usv-sim/Assets/Usv/Scenes/Usv_M16_Visual.unity` |
| 副本 SHA-256 | `de346bade2efca754911c728251c02902c35aeb8dd6e121f7b859e2c3954a065` |
| 对象计数 | `added_count=11`，`stripped_count=0` |
| 渲染管线 | HDRP `17.5.0`，Unity `6000.5.11f1` |
| 对照场景 | `Usv_M15_Disturb.unity`，SHA-256 `8339e060bc2738851b366317968439ae63181221f053f27948d11cc95e34f0ec` |

**表下详单**

1. **水面**【本机实测】：HDRP Water System。
   - `supportWater: 1`
   - `waterSimulationResolution: 256`
   - `waterScriptInteractionsMode: 0`
   - `waterFullCPUSimulation: 0`
2. **天空与曝光**【本机实测】：PhysicallyBasedSky、Volumetric Clouds，以及写入 `Assets/Usv/M16/Visual/M16_SkyFog_Profile.asset` 的 `Exposure Fixed EV100=13.5` 与 `Tonemapping ACES`。
3. **光照**【本机实测】：副本 `Directional Light`（`HDAdditionalLightData`，`100000 lux`）。
4. **环境与尾迹**【本机实测】：动态尾迹、近岸浮标与北岸码头。
5. **船体外观**【本机实测】【用户确认】：真实 MARUS 船体 `Assets/Models/marus_boat/marus_boat_model.fbx`，SHA-256 `1967299595b57deb89a02113067d9cd806a3c2f74c79f28a290836b44512d5d1`。
   - 许可证口径：方案 C「分项裁定 + 内部使用」，仅限内部科研使用，不对外分发。
6. **核心脚本**【盒上核对】：
   - `M16VisualSceneBuilder.cs`：`31126` B，SHA-256 `bed96f9e5a0b33e4ff34d0359d4ea25650573f229311c7104a233eeeaac8bc12`。
   - `M16VisualCameraRig.cs`：`7374` B，SHA-256 `14b369519b2be461b87e6602dd7a2d98a1823fd4df747451723c7f0ecf7814f2`。

## 2. 隔离与单测 {#m16-isolation}

| 检查 | 结果 |
| --- | --- |
| Unity EditMode `M16VisualIsolationTests` | `8/8 ok`（T1–T8）【本机实测】 |
| Python `test_m16_unit.py` | `11/11 ok`（0 skipped）【本机实测】 |
| 38 项受保护基线 | `38/38 ok`【本机实测】 |

## 3. 段 D 三视角 Play 截图 {#m16-seg-d}

- **时间**：2026-12-26 14:32–14:35 北京时间【本机实测】。
- **结论**：艏向与 `+Z` / ENU East 对齐（`0°` yaw offset），水线自然，用户已接受【用户确认】。
- **图片目录**：`assets/images/m16-visual-20261226/`。拷贝前后 SHA-256 一致【盒上核对】。

| 视角 | 文件 | 尺寸 | SHA-256 |
| --- | --- | --- | --- |
| `follow` | `m16_follow_20261226_143254.png` | 598×432 | `bf8e459d26f3b041dc84e3e1d354bfd3896e275bc398d58f20e9d13e455e1de4` |
| `topdown` | `m16_topdown_20261226_143254.png` | 598×432 | `48bead5ad2065a252415eaca9726b124fc63c6795df907a5e3cda79b7c7f7718` |
| `closeup` | `m16_closeup_20261226_143254.png` | 598×432 | `1d2423402f0f23f6d9f6a9955db1b76b3711634239933e381bdf37db6855289e` |

**表下详单**

1. **画面内容**【盒上核对】：
   - `follow`：跟随视角，可见船体、海面与天空。
   - `topdown`：俯视视角，可见船体与左下近岸。
   - `closeup`：近景可见船体、水线、远处浮标与右侧码头。

### 3.1 跟随视角 `follow`

![M16 段 D 跟随视角 Play 截图]({{ '/assets/images/m16-visual-20261226/m16_follow_20261226_143254.png' | relative_url }})

### 3.2 俯视视角 `topdown`

![M16 段 D 俯视视角 Play 截图]({{ '/assets/images/m16-visual-20261226/m16_topdown_20261226_143254.png' | relative_url }})

### 3.3 近景视角 `closeup`

![M16 段 D 近景视角 Play 截图]({{ '/assets/images/m16-visual-20261226/m16_closeup_20261226_143254.png' | relative_url }})

## 4. 段 E 零扰动 `calm_9` 回归与耗时对比 {#m16-seg-e}

- **时间**：回归 2026-12-26 14:45–15:00 北京时间；三方对比 2026-12-26 21:02 北京时间【本机实测】。
- **批次**：零扰动 `calm_9`，3 个策略 × 3 个留出用例，共 9 回合。

### 4.1 E1 对照组与 E2 视觉组

| 项目 | E1 对照组 | E2 视觉组 |
| --- | --- | --- |
| 场景 | `Usv_M15_Disturb.unity` | `Usv_M16_Visual.unity` |
| 场景 SHA-256 | `8339e060bc2738851b366317968439ae63181221f053f27948d11cc95e34f0ec` | `de346bade2efca754911c728251c02902c35aeb8dd6e121f7b859e2c3954a065` |
| 回合 | 9/9 | 9/9 |
| 到达率 | `100.0%` | `100.0%` |
| 安全事件 | `safety=0` | `safety=0` |
| 位姿对齐 | `pose_exact=27009/27009` | `pose_exact=27009/27009` |
| 速度对齐 | `twist_exact=27009/27009` | `twist_exact=27009/27009` |
| 回合中缺帧 | `mid_episode_missing_frames=0` | `mid_episode_missing_frames=0` |
| 跳变与最大差 | `jumps=0`，`max_diff=0.000e+00` | `jumps=0`，`max_diff=0.000e+00` |
| 耗时 | `wall_time_sec=148.324 s` | `wall_time_sec=167.681 s` |
| 录包 SHA-256 | `98bbaf5eb88164ff11c094fe5afe74726f589d755f04b6435dd66cafe20b9461` | `a9cd6bf558aced0bed1f9dc787853a4f6c60b57838d030a3c59a9d778b3dfd84` |

- **耗时差**【本机实测】：E2 相对 E1 增加 `+19.357 s`（`+13.05%`）。

### 4.2 策略指标

| 策略 | E1 终距均值 / 最差 / 平滑度 | E2 终距均值 / 最差 / 平滑度 | M15 历史终距均值 / 最差 / 平滑度 |
| --- | --- | --- | --- |
| `m14_candidate` | `0.2666 m` / `0.3030 m` / `0.2089 N` | `0.2667 m` / `0.3031 m` / `0.2087 N` | `0.2667 m` / `0.3031 m` / `0.2088 N` |
| `m12_candidate_0p02_20261225` | `0.3119 m` / `0.4001 m` / `0.1392 N` | `0.3118 m` / `0.4001 m` / `0.1392 N` | `0.3119 m` / `0.4001 m` / `0.1392 N` |
| `m5_los_pid_baseline` | `1.1383 m` / `1.6927 m` / `0.1495 N` | `1.1382 m` / `1.6927 m` / `0.1494 N` | `1.1382 m` / `1.6928 m` / `0.1494 N` |

- **共同结果**【本机实测】：三方均为 9/9 回合、到达率 `100.0%`、安全事件 `0`。

### 4.3 三方递归数值对比

| 对比 | `final_distance_m` 最大差 | `_trace_dist_after` 最大差 |
| --- | ---: | ---: |
| E2 vs E1 | `0.000181 m` | `0.007818 m` |
| E2 vs M15 历史 | `0.000125 m` | `0.001378 m` |
| E1 vs M15 历史 | `0.000225 m` | `0.007809 m` |

**表下详单**【本机实测】

1. **范围**：17,148 项数值，`len_mismatch=[]`，`bool_mismatch=[]`。
2. **门槛**：零扰动终距差值沿用 `0.02 m`。E2 vs E1 的 `_trace_dist_after` 最大差 `0.007818 m`，低于该门槛。
3. **对照**：E2 相对 M15 历史的差值，与 E1 复跑自身相对 M15 历史的差值处于同一量级。
4. **M15 历史路径**：`logs/m15_online/calm_9`。
5. **口径说明**：E2 目录内的 `m15_eval.md` 复用 M15 模板字面量，打印了 `Usv_M15_Disturb.unity`。实际运行场景以 `calm_9_scene_confirm_20261226_145743.json` 与 `calm_9_timing_20261226_145743.json` 记录的 `Usv_M16_Visual.unity` 为准。
6. **38 项受保护基线**：`38/38 ok`（`OK_38_OF_38`）。

### 4.4 停服后只读核对 {#m16-stop-check}

- **时间**：2026-12-26 21:09:20 北京时间【本机实测】。

| 项目 | 结果 |
| --- | --- |
| 残留进程 | `PROC_AFTER converter=0 odom=0 lockstep=0 adapter=0 recorder=0` |
| 端口 30052 | `PORT_30052_CLOSED=yes` |
| 端口 47561 | `PORT_47561_CLOSED=yes` |
| 38 项受保护基线 | `BASELINE_38_CHECK status=OK_38_OF_38` |
| 干跑返回码 | `STOP_BASELINE38_DRYRUN_RC=0` |
| 停服核对 | `M16_SEG_E_STOP_CHECK=OK` |

## 5. 结果边界 {#m16-boundary}

| 类别 | 结论 |
| --- | --- |
| 视觉 | 段 D 三视角截图已由用户接受【用户确认】 |
| 零扰动回归 | E2 与 E1、M15 历史的终距与逐帧距离差低于 `0.02 m`【本机实测】 |
| 耗时 | 视觉副本 `calm_9` 墙钟时间增加 `+13.05%`【本机实测】 |
| 许可证 | MARUS 船体按方案 C 仅限内部科研使用，不对外分发【用户确认】 |
| 上游边界 | M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】 |
| 阶段 1 | 「原版最小闭环」保持进行中 |
| 停服核对 | 2026-12-26 21:09:20 北京时间，进程与端口均已退出，38 项基线 `OK_38_OF_38`，`M16_SEG_E_STOP_CHECK=OK`【本机实测】 |

## 6. 后续 {#m16-next}

1. **结项**：M16「独立场景副本可视化升级」结项完成【本机实测】【用户确认】。
2. **上游口径**：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
3. **后续方向**：下一里程碑由用户另行决定。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-26，北京时间（Asia/Shanghai，UTC+8）<br>
· **状态**：M16「独立场景副本可视化升级」结项完成【本机实测】【用户确认】。<br>
· **上游口径**：M15 联机验证结项，`full_135` 止步于 M5 强横流安全门禁，暂不重跑【用户确认】。
