---
title: M4 段 E 实测记录
parent: 运行与验收
nav_order: 8
last_modified_date: 2026-12-18
description: M4 段 E「最小操作界面与操作员流程」的本机实测记录。两份场景配置各按操作员流程走完 1 遍「选配置 → 进入运行 → 重置 → 退出」，结果只写观测值和差值；用户于 2026-12-18 14:49 北京时间确认段 E 闭合。
---

# M4 段 E 实测记录
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .note }
> **本页性质**：已发布的 M4 段 E「最小操作界面与操作员流程」本机实测记录。
>
> - 实测时间：2026-12-18 04:31 至 14:47 北京时间。
> - 结果只写观测值和差值，并列出纸面对照值。
> - 用户于 2026-12-18 14:49 北京时间确认段 E 闭合【用户确认】。
> - 用户已于北京时间 2026-12-18 14:58 确认 M4 整体闭合【用户确认】。
> - 段 D 记录见 [M4 段 D 实测记录]({% link docs/operations/m4-seg-d.md %})。

## 一行结论 {#m4-sege-summary}

**结论摘要**

- **改动**：只新增 `training/m4_operator.py`。
- **流程**：两份场景配置各按操作员流程走完 1 遍「选配置 → 进入运行 → 重置 → 退出」。
- **调用**：两遍各 6 次调用全部 `outcome=ok`、退出状态 0。
- **位姿**：起始与重置后相对配置起点的位置差均为 `0 m`。
- **保存提示**：两遍退出 Play 时均记录为 `no`。
- **哈希**：20 个路径前后哈希不同 0 个。【本机实测】

- 航向差：seed 配置 `8.92409826e-08 rad`（与 float32 配置起点之差 `0 rad`）；pose 配置 `0 rad`。
- 重置后 `sim_time`：两遍均为响应 `0.0 s`、样本 stamp `0.0 s`。
- 顺序保护拦截次数：两遍均为 `0 次`。

## 1. 环境与范围 {#m4-sege-env}

- **操作系统**：Ubuntu 24.04.5 LTS。
- **Unity**：`6000.5.11f1`（HDRP `17.5.0`）。
- **ROS 2**：Jazzy。
- **Python**：`3.12.3`，解释器 `$HOME/venvs/usv-m3/bin/python`。
- **场景与船型**：`Usv_M3_Calm.unity`，单艇 `usv_a`。
- **操作界面形态**：命令行 + YAML（段 A 决定 1）【用户确认】。
- **节点方案**：方案甲，每遍流程前后 4 个节点全部重新启动【用户确认】。
- **4 个节点**：`m1_odom_combiner`、`m1_thrust_pair_converter`、`usv_sim_lockstep_node`、`marus2_ros_adapter`。
- **工程根目录**：下文路径相对 `$HOME/usv-projects/usv-platform/`。

### 1.1 段 E 设计 5 项决定【用户确认】（2026-12-18 04:18 北京时间）

| 序号 | 决定点 | 决定 |
| --- | --- | --- |
| 1 | 新增文件方式 | 只新增 `training/m4_operator.py` |
| 2 | 推进方式 | 重置前推进 2 次，重置后不推进 |
| 3 | 运行次数 | 两份配置各走 1 遍四步流程 |
| 4 | 节点启停方式 | 保持方案甲 |
| 5 | 保存场景提示记录 | 用 `exit-note` 显式记录 |

**表下详单**

1. **决定 1**：段 C、段 D 的 4 个既有脚本不改。
2. **决定 2**：每次 `advance` 先发左右推力各 `10.0 N`，再推进 1 个环境步；每遍共 2 个环境步。
3. **决定 3**：`m4_calm_seed.yaml` 与 `m4_calm_pose.yaml` 各 1 遍。
4. **决定 4**：两遍之间全部停节点、重新启动。
5. **决定 5**：记录值为 `yes`、`no` 或 `unknown`。

### 1.2 四步流程

1. **步骤 1 选配置**：`select <配置>`。
2. **步骤 2 进入运行**：启动 4 个节点并进入 Play；`precheck --stage before-enter`；`enter`。
3. **步骤 3 重置**：`advance` 第 1 次、第 2 次；`reset`（重置后不推进）。
4. **步骤 4 退出**：退出 Play；`exit-note`；停 4 个节点；`precheck --stage after-stop`。

## 2. 脚本与配置文件 {#m4-sege-files}

- `training/m4_operator.py`：`a7eed4f14fa7d8817bdb5ba282090d12e476100cc5a33f21633d7c7c1cc5d0cb`
  - 段 E 新增，1129 行，49915 B。
- `config/scenarios/m4_calm_seed.yaml`：`a17a363c82dd99aa2ef6e5a8d4ab61fd1769d7b4407436e5660d8c987d8cb060`
  - `seed=1`，`start.mode=seed`，`use_start_pose=false`。
- `config/scenarios/m4_calm_pose.yaml`：`842a062534b9cad230a87360b05be1dba57a3083f14d4c8c5be6cf39de9f8e18`
  - `seed=1`，`start.mode=pose`，`use_start_pose=true`；配置起点东 `0.0 m`、北 `5.0 m`、yaw `0.0 rad`。
- `unity/usv-sim/Assets/Usv/Scenes/Usv_M3_Calm.unity`：`0e53efc82f0f76d947202bebe2f7bdbac2f90b5307f390d43bbc953b7dfa0d99`
  - 场景基线。

## 3. 准备步骤 {#m4-sege-prep}

- **E0 只读核对与盒上校准**（2026-12-18 04:31 至 05:00 北京时间）：
  - 本机源码核对确认 4 个精确节点名【本机实测】。
  - 盒上将适配器匹配收紧为精确名称 `marus2_ros_adapter`，并加固 `ss`、`ps` 输出解析；离线测试 24 项全部结束且无失败【盒上核对】。
- **E1 写入**（2026-12-18 05:06:50 北京时间）：
  - 写入 `training/m4_operator.py`，哈希同第 2 节。
  - `py_compile` 与 `--help` 退出码均为 `0`；段 C、段 D 的 4 个既有脚本哈希全部 `SAME`【本机实测】。
- **E2 离线基线**（2026-12-18 05:08:05 北京时间）：
  - 生成 `logs/m4/seg_e_hashes_before.sha256`，20 个路径【本机实测】。
  - `m4_operator.py list` 退出码 `0`。

## 4. 两遍四步流程总览 {#m4-sege-overview}

| 场景 | 时间段（北京时间） | 位置差 | 航向差 | 保存场景提示 |
| --- | --- | --- | --- | --- |
| `m4_calm_seed` | 2026-12-18 05:09:38 至 05:15:45 | `0 m` | `8.92409826e-08 rad` | `no` |
| `m4_calm_pose` | select 05:16:43；执行 14:32:50 至 14:45:19 | `0 m` | `0 rad` | `no` |

**表下详单**

1. **本次目录**（`logs/m4/` 下）：
   - `m4_calm_seed`：`seg_e_m4_calm_seed_20261218_050938`
   - `m4_calm_pose`：`seg_e_m4_calm_pose_20261218_051643`
2. **四步流程记录**：两遍均为 `select → precheck:before-enter → enter → advance:第 1 次 → advance:第 2 次 → reset → exit-note:save_prompt=no → precheck:after-stop`，每步均有落盘记录。
3. **调用**：两遍各 6 次，全部 `outcome=ok`、退出状态 `0`；两次 `advance` 的 `sim_time` 分别为 `0.09999999776482582` 与 `0.19999999552965164`。
4. **位置差**：起始位置、重置后位置与配置起点之差；纸面对照 `≤ 0.05 m`。
   - seed 观测东 `0.0`、北 `0.0`；pose 观测东 `0.0`、北 `5.0`。
5. **航向差**：与 double 配置起点之差；纸面对照 `≤ 0.01 rad`。
   - seed 观测 yaw `2.399963140487671`；pose 观测 yaw `0.0`。
6. **重置前离开起点的距离**：seed `0.00115686242 m`，pose `0.00115686248 m`；只记录。
7. **重置后 `sim_time`**：纸面对照 `0 s`，允许差 `≤ 1e-3 s`。
8. **pose 一遍的时间间隔**：`select` 在 05:16:43 北京时间完成；节点终端此后被关闭，重新启动后 `precheck before-enter` 在 14:32:50 北京时间执行。

## 5. 节点、进程与端口检查 {#m4-sege-precheck}

| 检查 | 两遍结果 | 节点与端口 |
| --- | --- | --- |
| `precheck before-enter` | `ok` | 4 个节点各 `1`；`30052`、`47561` 监听 |
| `precheck after-stop` | `ok` | 4 个节点各 `0`；`30052`、`47561` 未监听 |
| `exit-note` | `play_exited=yes` | `save_prompt=no`；场景 sha256 与基线相同 |

**表下详单**

1. **`after-stop`**：两遍 `ros2 node list --no-daemon --spin-time 5` 返回码均为 `0` 且无输出；无相关进程【本机实测】。
2. **场景文件**：两遍各次检查记录的场景 sha256 均为 `0e53efc82f0f76d947202bebe2f7bdbac2f90b5307f390d43bbc953b7dfa0d99`。

## 6. E4 汇总与前后哈希核对 {#m4-sege-hash}

| 文件（`logs/m4/` 下） | SHA-256 | 结果 |
| --- | --- | --- |
| `seg_e_hashes_before.sha256` | `e6015696081a326d3f94fb6b7ed6693b9900cb2ff7e39fba402ad67f2400341a` | 20 行 |
| `seg_e_hashes_after.sha256` | `e6015696081a326d3f94fb6b7ed6693b9900cb2ff7e39fba402ad67f2400341a` | 与前者 `diff` 退出码 `0` |
| `seg_e_summary.csv` | `76d7d53f7678c608851832f2ae4d795ec22bd3029e4271ffd39351d5ec5c86ef` | 39 行数据加表头 |

- **时间**：2026-12-18 14:47:36 北京时间【本机实测】。
- **哈希比较**：比较 20 个路径，不同 0 个；场景文件在清单内。

## 7. M4 段 A 至段 E 收口状态 {#m4-sege-status}

| 段 | 内容 | 状态 |
| --- | --- | --- |
| A | 需求冻结 | 定稿，7 项决定【用户确认】 |
| B | 只读盘点 | 只读盘点结果已用于更新段 A 定稿 |
| C | 新增配置与读取 | 两份场景配置与读取模块供段 D、段 E 使用 |
| D | 按配置进入运行并重置 | 用户确认闭合（2026-12-18 04:14 北京时间） |
| E | 最小操作界面与操作员流程 | 用户确认闭合（2026-12-18 14:49 北京时间） |

- **段 F**：收尾核对与 M4 记录，已整理并发布。
- **M4 整体闭合**：用户已于北京时间 2026-12-18 14:58 确认 M4 整体闭合【用户确认】。

## 8. 边界与仍【未验证】事项 {#m4-sege-boundary}

- **保存场景提示**：段 D 记录中该项为【未验证】；段 E 两遍均记录为 `no`，场景 sha256 与基线相同【本机实测】。
- **不在 M4 范围内**：波浪、风、流、障碍、多艇、长时训练、性能评测【未验证】。
- **界面形态**：段 E 为命令行 + YAML；Unity Editor 窗口为后续可选增强，未做。
- **M3 遗留项**：保持原记录，不因 M4 改写。
- **本页状态**：已发布；用户已于北京时间 2026-12-18 14:58 确认 M4 整体闭合【用户确认】。
