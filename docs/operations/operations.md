---
title: 运行与验收
layout: default
nav_order: 3
has_children: true
permalink: /docs/operations
---

# 运行与验收
{: .no_toc }

本章节提供环境配置信息、可复现操作步骤和已有验证结果。

## 本章页面

<dl>
<dt><a href="{% link docs/operations/environment.md %}">环境与工程锁定</a></dt>
<dd>锁定的软件版本、Unity工程SHA、ROS2适配器SHA、工程结构、测试场景与记录目录</dd>

<dt><a href="{% link docs/operations/procedures.md %}">可复现操作</a></dt>
<dd>启动适配器（回环）、WASD键盘控制，以及测试场景运动验收、GNSS 核验、推进短脉冲、IMU / LiDAR / TF 核验、开源许可证审计与对称持续施力对照的已完成操作记录</dd>

<dt><a href="{% link docs/operations/verification.md %}">已有验证结果</a></dt>
<dd>历史验证记录、推进力单位换算、测试场景运动验收、GNSS 三项结论、推进与转向离散短脉冲、IMU / LiDAR 与 TF 树核验、开源许可证审计、对称持续施力对照、记录器局部验证、记录器修订版 rev-20261202-1220、表观纵荡阻尼辨识入口、已知现象与验证边界</dd>

<dt><a href="{% link docs/operations/dynamics-rev-20261202-1220.md %}">表观纵荡阻尼辨识（<span class="nowrap-id">rev‑20261202‑1220</span>）</a></dt>
<dd>阶段 A 冻结基线、阶段 B 首轮纵荡套件、定向补采、阶段 C 离线重算与两项机理只读诊断。记录门禁与表观系数，不是动力学及格，也不回写 Prefab</dd>

<dt><a href="{% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %}">Stage-1C A-Hold · <span class="nowrap-id">A3‑R8‑S6</span> 三轮对照（R1/R2/R3）</a></dt>
<dd>S6 回调组诊断三轮重复摘要：pre_enable_only；H7 覆盖分类与越线与否对照。验证摘要草稿，不是动力学 PASS，也不放宽门禁</dd>

<dt><a href="{% link docs/operations/m3-stop-point.md %}">M3 记录</a></dt>
<dd>M3 训练接口冒烟的记录：各段记录、五项闭合依据、相关文件哈希、注意事项与边界</dd>

<dt><a href="{% link docs/operations/m4-seg-d.md %}">M4 段 D 实测记录</a></dt>
<dd>M4 段 D「按配置进入运行并重置」的本机实测记录：两份场景配置各进入运行 2 次、观测量与纸面对照值、事后哈希与过程记录、边界与仍未验证事项</dd>

<dt><a href="{% link docs/operations/m4-seg-e.md %}">M4 段 E 实测记录</a></dt>
<dd>M4 段 E「最小操作界面与操作员流程」的本机实测记录：两份场景配置各走 1 遍四步操作流程、节点与端口检查、保存场景提示记录、事后哈希与 M4 段 A 至段 E 收口状态；用户已于北京时间 2026-12-18 14:58 确认 M4 整体闭合</dd>

<dt><a href="{% link docs/operations/m5-seg-e-f.md %}">M5 段 E 实测与段 F 汇总</a></dt>
<dd>M5 段 E 两条航线 ROS 2 + Unity 闭环实测记录与段 F 汇总：段 D 离线与段 E ros2 指标汇总、CSV 逐列差异、误差曲线图与 JCKY 纸面对照；段 E 实测与段 F 汇总已完成，已于 2026-12-19 03:28 北京时间确认 M5 整体收口</dd>

<dt><a href="{% link docs/operations/m6-seg-a-e.md %}">M6 段 A 至段 E 验收记录</a></dt>
<dd>M6「多场景评估库、rosbag2 记录回放与自动评估报告」段 A 至段 E 验收记录：4 场景 × 2 遍静水闭环、mcap 录制与重映射回放冒烟、纯 Python SVG 自动报告；已正式结项（2026-12-20 北京时间，用户确认收口）</dd>

<dt><a href="{% link docs/operations/m7-seg-a-e.md %}">M7 段 A 至段 E 验收记录</a></dt>
<dd>M7「仿真环境扰动、传感器噪声与避障闭环」段 A 至段 E 验收记录：独立 m7 外层封装与改进 APF、4 场景 × 2 遍 ROS 2 + Unity + mcap 套件、离线与实机冒烟产物及 SHA-256；已正式结项（2026-12-20 北京时间，用户确认收口）</dd>

<dt><a href="{% link docs/operations/m8-seg-a-e.md %}">M8 段 A 至段 E 验收记录</a></dt>
<dd>M8「仿真-实艇统一部署接口与安全保护层」段 A 至段 E 验收记录：安全保护壳与双后端适配、离线 f1–f6 ×2、ROS 2 + Unity 锁步 + mcap（f1/f2/f3/f5 ×2）及完整 SHA-256；已正式结项（2026-12-21 北京时间，用户确认收口）</dd>

<dt><a href="{% link docs/operations/m9-seg-e.md %}">M9 段 E 验收记录</a></dt>
<dd>M9「具身智能策略训练闭环」段 E 验收记录：方案 A 合成节点修复与阶段 2 核验、观测连续性检查同步、第 5 步 6 回合联合验收、5 seed × 3 策略 15 回合 ros2_m3 正式评测及完整 SHA-256（2026-12-21 北京时间，用户确认段 E 实测基线）；已正式结项（2026-12-22 北京时间，用户确认收口）</dd>

<dt><a href="{% link docs/operations/m10-seg-a-e.md %}">M10 段 A 至段 E 验收记录</a></dt>
<dd>M10「v2 多起点、多目标评测与训练接口 + 精选 M9 遗留边界补核」段 A 至段 E 验收记录：6 个 v2 白名单文件、段 E ros2_m3 共 24 回合、按正确回合对齐补核 24,023 / 24,023 帧逐位一致，以及两项边界现象；段 E 验证已按确认结束（2026-12-22 05:36 北京时间，用户确认）；已正式结项（2026-12-22 06:11 北京时间，用户确认 M10 整体结项）</dd>

<dt><a href="{% link docs/operations/m11-seg-a-f.md %}">M11 段 A 至段 F 验收记录</a></dt>
<dd>M11 方向 B「先收口 M10 两项边界，再做 v2 正式策略训练与对比实验」段 A 至段 F 记录：5 种子离线 CEM 训练、200 步与 600 步离线 / 联机复评、录包就绪核验与首帧对齐，以及已知边界；600 步联机留出集 M11 与 M5 到达率均为 100%，M11 平均终距 0.0317 m，但推力变化更大；已正式结项（2026-12-22 23:30 北京时间，用户确认 M11 结项）</dd>

<dt><a href="{% link docs/operations/m12-seg-a-e.md %}">M12 段 A 至段 E 验收记录</a></dt>
<dd>M12「降低 M11 策略推力抖动」段 A 至段 E 记录：三组降抖办法离线对照、办法 1 四档 × 5 种子重训、办法 3 组合评测，以及候选 ros2_m3 联机 18 回合复评与结果边界；联机留出集候选到达率 100%，全程平滑度 0.1392 N，低于上限 0.2242 N，平均终距 0.3119 m，大于 M11；已正式结项（2026-12-23 01:58 北京时间，用户确认 M12 结项）</dd>

<dt><a href="{% link docs/operations/m13-seg-a-e.md %}">M13 段 A 至段 E 验收记录</a></dt>
<dd>M13「风、浪、流扰动下的策略评测」段 A 至段 E 记录：海流、风、浪单一扰动下 M12 候选、M11 种子 20261225 与 M5 的离线 432 回合对照，ros2_m3 联机零扰动 9 回合核对与补检，以及重训建议与结果边界；M12 候选在波浪、横风、轻中横流下留出集到达率 100% 且全程无安全事件，短板集中在迎头风流，自动建议考虑重训；已正式结项（2026-12-23 14:38 北京时间，UTC+8【用户确认】）</dd>

<dt><a href="{% link docs/operations/m14-headon-retrain.md %}">M14 重训记录</a></dt>
<dd>M14「迎头风流扰动重训」记录：从 M12 候选热启动的首轮至第四轮离线训练与离线评测，以及第三轮候选段 E Unity 零扰动联机对照验证 E-0 至 E-3；第三轮 lambda_0p01/seed_20261229 离线 partly_met，留出集满足 10/15，平滑度 15/15，安全 0/0/0；段 E 零扰动 9 回合录包 27009 / 27009 帧一致，只逐项记录结果；扰动下联机表现仍未验证；已正式结项（2026-12-24 22:12 北京时间，UTC+8【用户确认】）</dd>

<dt><a href="{% link docs/operations/m15-online-disturb.md %}">M15 联机扰动验证记录</a></dt>
<dd>M15「Unity 联机侧风、浪、流扰动注入与扰动下联机验证」记录：方式甲新增扰动注入，段 D 写入 20 个文件，Python 单测 17/17 ok，Unity EditMode 3/3 ok；calm_9 零扰动 9/9 与 M14 段 E 联机差值均为 ±0.0000 m；priority_45 为 45/45，安全事件 0；full_135 在 M5 强横流处因 safety=97 停机，未生成结果文件。M15 联机验证结项，full_135 止步于 M5 强横流安全门禁，暂不重跑。</dd>

<dt><a href="{% link docs/operations/m16-visual-upgrade.md %}">M16 独立场景副本可视化升级记录</a></dt>
<dd>M16「独立场景副本可视化升级」记录：独立场景副本 Usv_M16_Visual.unity 的 HDRP 水面、天空与 MARUS 船体外观；EditMode 8/8 ok，Python 单测 11/11 ok，38 项受保护基线 38/38 ok；段 D 三视角 Play 截图已由用户接受；段 E calm_9 零扰动回归中，视觉组与对照组的终距与逐帧距离差低于 0.02 m，耗时增加 +13.05%。结项完成。</dd>

<dt><a href="{% link docs/operations/m17-real-vessel-offline.md %}">M17 阶段 A v2 与阶段 A-J1 离线验证汇总</a></dt>
<dd>M17 实艇最小验证的离线部分汇总：阶段 A v2 为 13/13 ok；阶段 A-J1 智海一号离线适配三步为 16/16、23/23、15/15 ok，J1–J27 全覆盖；实艇前置核对清单 C-01 至 C-08 全部未验证。离线部分已收口，实艇项全部未验证。</dd>

<dt><a href="{% link docs/operations/m17-real-vessel-offline.md %}#m17-stage-a-j2">M17 阶段 A-J2 智海二号离线验证汇总</a></dt>
<dd>M17 阶段 A-J2 智海二号离线协议与安全参数适配汇总（纯离线 stop_only，不接实艇）：三步为 57/57、112/112、111/111 ok；零回归 A-J1 为 16/16、23/23（含 J17）、15/15 ok，阶段 A v2 为 13/13 ok；智海二号上艇前核对清单与只读归档包已于 2026-12-29 02:44 北京时间封存。离线部分已封存，智海二号实艇物理项全部未验证。</dd>

<dt><a href="{% link docs/operations/m17-real-vessel-offline.md %}#m17-stage-a-j3">M17 阶段 A-J3 多艇统一离线接口与 ROS 2 桥接</a></dt>
<dd>M17 阶段 A-J3 多艇统一离线接口与 ROS 2 桥接汇总（纯离线 stop_only，不接实艇）：三步为 111/111、110/110、176/176 ok；三套既有零回归维持原计数；只读归档包已于 2026-12-29 21:18:52 北京时间封存。离线部分已封存，真实 ROS 2 Jazzy 挂接与实艇物理项全部未验证。</dd>

<dt><a href="{% link docs/operations/m15-online-disturb.md %}#m15-m5-ilos-v2-offline-ab">M5 ILOS v2 离线沙盒与 144 回合全量离线 A/B 对照</a></dt>
<dd>针对 M15 强横流安全门禁的盒上离线对照：保持 M8 安全门禁参数零改动。官方 m13_disturb_suite_v1 共 144 个配对回合，到达由 104/144 到 118/144，安全停机回合由 5 到 0，结局退化 0。实艇、联机与 full_135 现场包仍未验证。</dd>

<dt><a href="{% link docs/operations/m15-online-disturb.md %}#m15-m5-ilos-v2-online-ab">M5 ILOS v2 强横流 Ubuntu 真实 Unity + ROS 2 联机实测</a></dt>
<dd>2026-12-30 北京时间（Asia/Shanghai）：10/10 回合；到达 1/5 → 5/5，安全事件 317 → 0【本机实测】；实艇仍【未验证】。</dd>

<dt><a href="{% link docs/operations/m17-real-vessel-offline.md %}#m17-aj3-real-rclpy">M17 阶段 A-J3 真实 ROS 2 Jazzy rclpy 纯离线回环验收</a></dt>
<dd>2026-12-30 北京时间（Asia/Shanghai）：Ubuntu 真实 rclpy 纯离线回环重跑为 106/106 ok；ROS_DOMAIN_ID=47，仅虚拟串口，严格 stop_only【本机实测】；实艇仍【未验证】。</dd>

<dt><a href="{% link docs/operations/m17-real-vessel-offline.md %}#m17-aj4-sim-telemetry">M17 阶段 A-J4 仿真遥测到 A-J3 多艇 rclpy 纯离线联调</a></dt>
<dd>2026-12-30 北京时间（Asia/Shanghai）：Step 1 盒上单测 21/21 ok【盒上核对】；Step 2 Ubuntu 真实 rclpy 纯离线联调 26/26 ok【本机实测】；实艇仍【未验证】。</dd>

<dt><a href="{% link docs/operations/m17-real-vessel-offline.md %}#m17-live-odom-readonly">M17 实时只读遥测接入（隔离副本与域 47 端到端实测）</a></dt>
<dd>2027-01-02 北京时间（Asia/Shanghai，UTC+8）：双端单测均为 61/61 ok【本机实测】【盒上核对】；Ubuntu 域 47 模拟 /usv/odom 的真实 rclpy 端到端测试已完成，严格 stop_only【本机实测】。另附<a href="{% link docs/operations/m17-real-vessel-offline.md %}#m17-checkpoint4-unity-readonly">检查点 ④ 操作清单</a>【方案建议】【未验证】。检查点 ④ 前置条件（Unity 不启推力链路能否输出 <code>/usv/odom</code>）尚待验证。</dd>

<dt><a href="{% link docs/operations/git-versioning.md %}">全工程 Git 本地版本化记录</a></dt>
<dd>2026-12-30 至 2026-12-31 北京时间（Asia/Shanghai）：主工程根仓库 main（441 个文件，440/440 ok）与 unity/usv-sim/ 及 2 个子模块 local/usv-baseline（210 项，223/223 ok）本地基线已收口【本机实测】；4 个基线均已推送至独立私有仓库，远端提交号与本地一致【本机实测】【盒上核对】。</dd>

</dl>

{: .metadata }
**页面元数据**：文档整理日期 2026-12-07，Asia/Shanghai（UTC+8）<br>
· **状态**：已发布（2026-12-07，PR #15）。<br>
· **增补**：表观纵荡阻尼辨识入口；2026-12-07 再增补 Stage-1C A-Hold A3-R8-S6 三轮对照入口（验证摘要草稿；不是动力学 PASS，也不放宽门禁）。
<br>· **2027-01-02**：北京时间（Asia/Shanghai，UTC+8），增补 M17 实时只读遥测接入与域 47 端到端实测，以及检查点 ④ 操作清单【方案建议】；Unity Play 实时只读联调仍【未验证】。
