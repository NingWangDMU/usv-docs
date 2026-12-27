---
title: Stage-1C A-Hold · A3‑R8‑S6 三轮对照（R1/R2/R3）
parent: 运行与验收
nav_order: 5
last_modified_date: 2026-12-07
description: S6 回调组诊断三轮重复（R1/R2/R3）验证摘要；pre_enable_only；不是动力学 PASS，也不放宽门禁
permalink: /docs/operations/stage1c-a-hold-a3r8-s6-three-round
---

# Stage-1C A-Hold · A3‑R8‑S6 三轮对照（R1/R2/R3）
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

{: .warning }
- **本页性质**：是 **GitHub Pages 文档站** `NingWangDMU/usv-docs`（[https://ningwangdmu.github.io/usv-docs/](https://ningwangdmu.github.io/usv-docs/)）上的**验证摘要草稿**，已于 2026-12-07（UTC+8）随 PR #15 发布到本站。
- **发布不等于**：放宽任何门禁，也不等于批准新的采集。
- **不是实时复查**：本页不是打开页面时的实时复查，也**不是**动力学 / 完整曲线 / 许可证通过。

{: .note }
**首次补记背景（2026-12-07，UTC+8）**

- 起草本页时，线上站与仓库 `main`（tip `9bd1066b82ceffb04e2fd291f171d2dde534bd56`，已合并 PR #14 表观纵荡阻尼辨识）尚无 Stage-1C A-Hold / A3-R8-S6 / R1 / R2 / R3 专页
- 本页为首次补记，其后随 PR #15（合并提交 `6fcd179f`）发布。【盒上核对】

路径占位：`$HOME`、`$MARUS_COPY=$HOME/usv-projects/marus2-example-a3r6`、`$ROS2_WS`、`$RECORDS`。正文不写死个人主目录。

| 标签 | 本页如何使用 |
| --- | --- |
| **官方** | 只读源码 / Prefab / 消息定义事实 |
| **本机实测** | Ubuntu 实跑回贴与包内可复核数值 |
| **截图实测** | 截图证据（本页未新增） |
| **云端电脑离线** | box 上对 R3 包的离线分析 |
| **代码审查** | 对编排器 / 门禁读法的代码核对 |
| **方案建议** | 后续待定项；不是结论 |
| **未验证** | 未能由已核验产物证明的事项 |
| **用户确认** | 用户当场确认的 GUI 动作 |
| **由文件名推断** | CSV 文件名里的 UTC 时间戳换算 |

---

## 0. 先看这里（给新手）

1. 这是 **S6 回调组诊断** 的 **三轮重复**（R1 / R2 / R3），配置为 `pre_enable_only=true`、`cb_trace=true`、`cb_group_mode=default`、`watch_csv_mode=stat_only`。保持窗约 5 s，**不做 enable / 驱动**。【本机实测】
2. **形状三轮一样**：晚到的 PWM，晚在「中间件收到之后、回调开始之前」，不是回调本身慢；`recv_ts` 相邻间隙最大约 0.0503–0.0504 s（无 >0.10）。【盒上核对】
3. **越线不一致**：R1 未越线，R2 越线（`FAIL_STOP heartbeat_gap_gt_force_hold_window`），R3 未越线。【本机实测】+【盒上核对】
4. 迟到分类（thr=0.05）三轮都是 **not_blocked**。【盒上核对】
5. **`RESULT_OK=True` 不是 PASS**；本页任何一轮都不是动力学 PASS，也不是「已修好」。【方案建议】边界声明

---

## 1. 测了什么、没测什么

**做了**：同一 S6 测量配置下独立跑满三轮 `pre_enable` 保持窗；记录 PWM `recv_gap`、cb_trace、`begin−recv` 覆盖分类、`recv_ts` 相邻间隙；R3 另有系统采样（mpstat/vmstat/proc）与包归档。【本机实测】

**没做**：未放宽门禁；未改采样方案；未开备选 G / S7；未裁决 `T200` / `forceReq_N`；未把采样开销或探针开销写成根因；未在官方 `ExampleScene` 或实艇上重复。【未验证】/【方案建议】

---

## 2. 三种间隙不要混读

| 名称 | 含义 | 门禁用它吗 |
| --- | --- | --- |
| **`pwm_max_gap_s` / `recv_gap`** | 编排器 `on_pwm` 用 wall 时钟看到的相邻 PWM **开始**间隙（代码审查）【盒上核对】 | 是（保持窗内 >0.20 s → `FAIL_STOP`） |
| **窗内 `recv_gap`** | 只统计保持窗内的上述间隙 | 是（trip 判据） |
| **`begin−recv`** | 单次「`recv_ts` → 回调 begin」排队 / 调度延迟；用于 H7 覆盖分类 | **否**（不是门禁直接判据） |

另：`recv_ts` 相邻间隙描述的是中间件接收时间是否「准时」；精确采集点【未验证】。

---

## 3. R3 单轮摘要（2026-12-07）

| 量 | 值 | 标签 |
| --- | --- | --- |
| 保持窗 | 11:44:54.887–11:44:59.894 CST（UTC+8） | 本机实测 |
| 窗长 / 终点 | **5.007 s**，`window_end_kind=hold_end` | 云端电脑离线 |
| 窗内 max `recv_gap` | **0.130696 s** → **未 trip** | 云端电脑离线 |
| `pwm_max_gap_s` | **0.130696**（落在 **hold**，不是 setup） | 云端电脑离线 |
| thr 0.05 迟到分类 | **18/18 not_blocked** | 云端电脑离线 |
| thr 0.20 迟到 | **0** | 云端电脑离线 |
| `recv_ts` 相邻间隙 max | **0.050326 s**（无 >0.10） | 云端电脑离线 |
| `n_cb_trace` | **679** | 本机实测 / 云端电脑离线 |
| CSV 最终 SHA256 | `b8d8828b89a838e92c728eb3092f8c6a0d6cb4bc61beb6e25dc668d5734c2fa8`（正文不在包内） | 本机实测 |
| `orch_cb_trace.csv` SHA256 | `d1a47541d5abb84b9f129c12b23a178f132a85997454c0666359e67df163867c` | 云端电脑离线 |
| 分析脚本 `analyze_s6_cbtrace.py` | **未改**，SHA256 `31bdc25d24ceba94e81fc3157dd406ee07cecb972f327d83aa5f7ef4bbad149f` | 云端电脑离线 |
| R3 包 | `$HOME/stage1c_a_hold_a3r8_s6r3_pkg.tar.gz`，574748 B，SHA256 `6349bcd8acb032fa265a8a8ff7981eb4b4c8a12392cb1d4bffdf3f20d85029bd` | 本机实测 |
| 离线报告（箱内，未改原文） | SHA256 `9e1feec4fecdad1b6e9ac4d37a05410fc141c7573ffb773d4a9dbeb33ddbbf3f`（15984 B） | 云端电脑离线 |
| enable | 全程无 `enable=true`；收尾仅 `set_enable false` | 本机实测 |
| Play | Don't Save 退出【用户确认】；CSV 文件名 UTC `20261207_033856` → **11:38:56 CST**（由文件名推断）【未验证】 | 用户确认 / 由文件名推断 |

---

## 4. 三轮对照表

| 量 | R1 | R2 | R3 |
| --- | --- | --- | --- |
| 收尾 | `ok`，`hold_end` | `FAIL_STOP`，`hold_aborted` | `ok`，`hold_end` |
| 窗长 (s) | 5.013 | 3.991 | 5.007 |
| 窗内 max `recv_gap` | 0.1699（未 trip） | **0.2126（trip）** | 0.1307（未 trip） |
| `pwm_max_gap_s`（阶段） | 0.213（**setup**） | 0.213（**hold**=trip） | 0.131（**hold**） |
| thr 0.05 迟到 | 23/23 not_blocked | 14/14 not_blocked | 18/18 not_blocked |
| `recv_ts` 间隙 max | ≈0.0504；无 >0.10 | ≈0.0504；无 >0.10 | ≈0.0503；无 >0.10 |

数值来自同一分析脚本与窗口辅助脚本的离线重算；R2 窗终点用 `hold_aborted`（适配修改，见离线报告）。【盒上核对】

---

## 5. 按预登记口径可写的结论

> 三次独立观察一致：迟到时互斥组基本空着；H7 作主因持续被削弱；N=3，仍弱。

> 越线与否像门限附近自然波动；三轮仍不足以定规律。

**禁止写成**：「H7 已证伪」「根因是…」「已修好」「门禁坏了」「已定位」「`RESULT_OK=True` 是 PASS」「动力学 PASS」「采样开销是根因」。【方案建议】口径约束

---

## 6. NOTE（简写）

- 编排器控制台在 trace 写完后出现过 `Destroyable` 类异常（R1 也有）——NOTE，【未验证】。
- 适配器 SIGINT 后端口约 6 s 释放，进程残留约 1–2 分钟再退出（R1/R2/R3 同类）——NOTE。【本机实测】
- Unity `dvl_probe` 行数 0（三轮相同）——NOTE。【本机实测】
- R3 `pwm_cadence` 的 `send_gap` 几乎全空，不影响门禁用的 `recv_gap`——NOTE。【盒上核对】
- `T200` / `forceReq_N` 许可仍未决；**不得**拿本页结果绕过。【方案建议】
- 门禁未放宽；采样开销【未验证】，不得当根因。

---

## 7. 证据索引

| 对象 | SHA256（完整） |
| --- | --- |
| R3 包 `stage1c_a_hold_a3r8_s6r3_pkg.tar.gz` | `6349bcd8acb032fa265a8a8ff7981eb4b4c8a12392cb1d4bffdf3f20d85029bd` |
| R3 `orch_cb_trace.csv` | `d1a47541d5abb84b9f129c12b23a178f132a85997454c0666359e67df163867c` |
| R3 CSV 最终（仅哈希） | `b8d8828b89a838e92c728eb3092f8c6a0d6cb4bc61beb6e25dc668d5734c2fa8` |
| `analyze_s6_cbtrace.py`（未改） | `31bdc25d24ceba94e81fc3157dd406ee07cecb972f327d83aa5f7ef4bbad149f` |
| 箱内离线报告（未改原文） | `9e1feec4fecdad1b6e9ac4d37a05410fc141c7573ffb773d4a9dbeb33ddbbf3f` |

工程对照路径：`$MARUS_COPY`、`$ROS2_WS`、`$RECORDS`、`$HOME/stage1c_a_hold_a3r8_s6r3*`。

{: .important }
阶段 1 总体仍保持进行中。本页是已整理的验证摘要草稿（已随 PR #15 发布），**不授权**新的采集，也不把三轮观察写成根因或修复。

{: .metadata }
**页面元数据**: 文档整理日期 2026-12-07，Asia/Shanghai（UTC+8） · 状态: 已发布（2026-12-07，PR #15） · 起草时线上站 `main` tip 为 `9bd1066b`（PR #14 表观纵荡阻尼辨识），尚无本专页 · 证据截止 R3-17 离线报告
