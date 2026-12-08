---
title: 问题与记录
layout: default
nav_order: 4
has_children: true
permalink: /docs/issues
---

# 问题与记录
{: .no_toc }

本章节记录已知问题、待验证项和注意事项。

## 本章页面

<dl>
<dt><a href="{% link docs/issues/known-issues.md %}">已知问题清单</a></dt>
<dd>渲染异常、GNSS / IMU 发布频率与设定不一致、数值正确性无法核验、推进曲线与动力学精度未验收、官方示例默认 TF 树不含根边、开源许可证未全部核实；艇体速度 / 位移已记录但精度未评价</dd>

<dt><a href="{% link docs/issues/code-status.md %}">源码与状态限定</a></dt>
<dd>当前HEAD与历史脚本差异、未跟踪备份、原场景与测试场景边界、方案 A 未持久改写、开源许可证只读分类与仍存缺口、对称持续施力会话未保存未 Apply</dd>
</dl>

{: .metadata }
**页面元数据**：文档整理日期 2026-11-30<br>
· **状态**：2026-11-30 已纳入站点，记录阶段 1 对称持续施力对照（窗口规则修订）。<br>
· **速度 / 位移**：条目保持旧锚点，并补记持续施力对照（不是动力学通过）。
