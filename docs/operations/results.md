---
title: 验证结果（已迁移）
parent: 运行与验收
nav_exclude: true
redirect_to: /usv-docs/docs/operations/verification
---

# 页面已迁移

此页面内容已完整迁移到 [已有验证结果]({% link docs/operations/verification.md %})。本页保留为旧 URL 的迁移说明，**不再自动跳转**，方便查看下面的迁移列表与锚点映射表。

{: .note }
带旧锚点的链接（`#已有验证记录`、`#已知现象`、`#验证边界说明`）仍会自动转到 [已有验证结果]({% link docs/operations/verification.md %}) 中的对应小节；不带锚点打开本页时停留在本页。

<script>
(function () {
  var DEST = "{{ '/docs/operations/verification/' | relative_url }}";
  var MAP = {
    '已有验证记录': true,
    '已知现象': true,
    '验证边界说明': true
  };
  function normalizeHash(raw) {
    if (!raw) return '';
    var h = String(raw).replace(/^#/, '');
    // Decode once or twice (some clients leave percent-encoding).
    for (var i = 0; i < 2; i++) {
      try {
        var d = decodeURIComponent(h);
        if (d === h) break;
        h = d;
      } catch (e) { break; }
    }
    return h.trim();
  }
  function redirectIfMapped() {
    var hash = normalizeHash(window.location.hash);
    if (!hash || !MAP[hash]) return false;
    var target = DEST + '#' + encodeURIComponent(hash);
    // Avoid a no-op replace loop if somehow already on the destination.
    var here = window.location.pathname.replace(/\/index\.html$/, '/');
    if (here.indexOf('/docs/operations/verification') !== -1) return false;
    window.location.replace(target);
    return true;
  }
  // Run immediately (inline), on DOM ready, and when only the hash changes
  // without a full navigation (e.g. in-page hash edit / some preview tools).
  redirectIfMapped();
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', redirectIfMapped);
  }
  window.addEventListener('hashchange', redirectIfMapped);
})();
</script>

{: .important }
本页内容已迁移：
- **已有验证记录** → [已有验证结果 §已有验证记录]({% link docs/operations/verification.md %}#已有验证记录)
- **已知现象** → [已有验证结果 §已知现象]({% link docs/operations/verification.md %}#已知现象)
- **验证边界说明** → [已有验证结果 §验证边界说明]({% link docs/operations/verification.md %}#验证边界说明)
- **阶段 1 测试场景运动验收**（2026-11-25 增补，不是本旧页原有锚点）→ [已有验证结果 §阶段 1 测试场景运动验收]({% link docs/operations/verification.md %}#阶段-1-测试场景运动验收)
- **GNSS / GPS 精度、发布频率与坐标系约定**（2026-11-25 增补，不是本旧页原有锚点）→ [已有验证结果 §GNSS / GPS 精度、发布频率与坐标系约定]({% link docs/operations/verification.md %}#gnss-gps-约定核验)
- **推进与转向闭环核验（离散短脉冲）**（2026-11-25 增补，不是本旧页原有锚点）→ [已有验证结果 §推进与转向闭环核验]({% link docs/operations/verification.md %}#推进与转向闭环核验)
- **IMU / LiDAR 与 TF 树核验**（2026-11-27 增补，不是本旧页原有锚点）→ [已有验证结果 §IMU / LiDAR 与 TF 树核验]({% link docs/operations/verification.md %}#imu-lidar-tf-树核验)
- **开源许可证审计**（2026-11-29 增补，不是本旧页原有锚点）→ [已有验证结果 §开源许可证审计]({% link docs/operations/verification.md %}#开源许可证审计)
- **对称持续施力对照（窗口规则修订）**（2026-11-30 增补，不是本旧页原有锚点）→ [已有验证结果 §对称持续施力对照]({% link docs/operations/verification.md %}#对称持续施力对照)
- **记录器局部验证**（2026-11-25 增补，不是本旧页原有锚点）→ [已有验证结果 §记录器局部验证]({% link docs/operations/verification.md %}#记录器局部验证)
- **记录器修订版 rev-20261202-1220**（2026-12-02 增补，不是本旧页原有锚点）→ [已有验证结果 §记录器修订版 rev-20261202-1220]({% link docs/operations/verification.md %}#记录器修订版-rev-20261202-1220)
- **表观纵荡阻尼辨识（rev-20261202-1220）**（2026-12-03 增补，不是本旧页原有锚点）→ [表观纵荡阻尼辨识（rev-20261202-1220）]({% link docs/operations/dynamics-rev-20261202-1220.md %})；验证页入口见 [已有验证结果 §表观纵荡阻尼辨识（rev-20261202-1220）]({% link docs/operations/verification.md %}#表观纵荡阻尼辨识rev-20261202-1220)
- **Stage-1C A-Hold · A3-R8-S6 三轮对照（R1/R2/R3）**（2026-12-07 增补）→ [专页]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %})；验证页入口见 [已有验证结果 §Stage-1C A-Hold · A3-R8-S6 三轮对照]({% link docs/operations/verification.md %}#stage1c-a-hold-a3r8-s6-三轮对照)

## 锚点映射

| 旧锚点 | 新位置 |
|:-------|:-------|
| `#已有验证记录` | [已有验证结果 §已有验证记录]({% link docs/operations/verification.md %}#已有验证记录) |
| `#已知现象` | [已有验证结果 §已知现象]({% link docs/operations/verification.md %}#已知现象) |
| `#验证边界说明` | [已有验证结果 §验证边界说明]({% link docs/operations/verification.md %}#验证边界说明) |
| 阶段 1 测试场景运动验收（新章节） | [已有验证结果 §阶段 1 测试场景运动验收]({% link docs/operations/verification.md %}#阶段-1-测试场景运动验收) |
| GNSS / GPS 约定核验（新章节） | [已有验证结果 §GNSS / GPS 精度、发布频率与坐标系约定]({% link docs/operations/verification.md %}#gnss-gps-约定核验) |
| 推进与转向闭环核验（新章节） | [已有验证结果 §推进与转向闭环核验]({% link docs/operations/verification.md %}#推进与转向闭环核验) |
| IMU / LiDAR 与 TF 树核验（新章节） | [已有验证结果 §IMU / LiDAR 与 TF 树核验]({% link docs/operations/verification.md %}#imu-lidar-tf-树核验) |
| 开源许可证审计（新章节） | [已有验证结果 §开源许可证审计]({% link docs/operations/verification.md %}#开源许可证审计) |
| 对称持续施力对照（新章节） | [已有验证结果 §对称持续施力对照]({% link docs/operations/verification.md %}#对称持续施力对照) |
| 记录器局部验证（新章节） | [已有验证结果 §记录器局部验证]({% link docs/operations/verification.md %}#记录器局部验证) |
| 记录器修订版 rev-20261202-1220（新章节） | [已有验证结果 §记录器修订版 rev-20261202-1220]({% link docs/operations/verification.md %}#记录器修订版-rev-20261202-1220) |
| 表观纵荡阻尼辨识（rev-20261202-1220）（新章节） | [表观纵荡阻尼辨识（rev-20261202-1220）]({% link docs/operations/dynamics-rev-20261202-1220.md %})；验证页入口见 [已有验证结果 §表观纵荡阻尼辨识（rev-20261202-1220）]({% link docs/operations/verification.md %}#表观纵荡阻尼辨识rev-20261202-1220) |
| Stage-1C A-Hold · A3-R8-S6 三轮对照（R1/R2/R3）（新章节） | [Stage-1C A-Hold · A3-R8-S6 三轮对照（R1/R2/R3）]({% link docs/operations/stage1c-a-hold-a3r8-s6-three-round.md %})；验证页入口见 [已有验证结果 §Stage-1C A-Hold · A3-R8-S6 三轮对照]({% link docs/operations/verification.md %}#stage1c-a-hold-a3r8-s6-三轮对照) |

[前往已有验证结果]({% link docs/operations/verification.md %}){: .btn .btn-primary }

---

{: .metadata }
**兼容页**

- 文档整理日期 2026-12-07，Asia/Shanghai（UTC+8）
- 旧锚点映射保持不变
- 增补表观纵荡阻尼辨识专页入口；2026-12-07 再增补 Stage-1C A-Hold A3-R8-S6 三轮对照入口
- 状态: 旧URL兼容页（迁移说明，不自动跳转；旧锚点仍转到新位置）
- 已发布（2026-12-07，PR #15）
