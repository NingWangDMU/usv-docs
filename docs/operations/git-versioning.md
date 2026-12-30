---
title: 全工程 Git 本地版本化记录
parent: 运行与验收
nav_order: 22
last_modified_date: 2026-12-31
description: 主工程根仓库与 unity/usv-sim/ 独立仓库、两个子模块的本地 Git 基线记录。根仓库在本地 main，Unity 独立仓库和两个子模块在本地 local/usv-baseline，均未推送。
---

# 全工程 Git 本地版本化记录
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. 结论

- **记录日期**：2026-12-31，北京时间（Asia/Shanghai）。
- **结论**：主工程已建立 4 个本地 Git 基线，全部未推送【本机实测】【用户确认】。根仓库没有配置远端；Unity 独立仓库和两个子模块仍保留原有上游 `origin`，本次没有向这些远端推送。
  - 根仓库 `$HOME/usv-projects/usv-platform/`：分支 `main`，提交 `ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c`。
  - Unity 独立仓库 `$HOME/usv-projects/usv-platform/unity/usv-sim/`：分支 `local/usv-baseline`，提交 `2b126f2baced1bd7ba887f1d4cd1e33a990e51e9`。
  - 子模块 `marus2-core`：分支 `local/usv-baseline`，提交 `d52b25756b565a27c7d5600e84435b3582cf31c5`。
  - 子模块 `marus2-sensors-grpc`：分支 `local/usv-baseline`，提交 `396e7119989f48e641f5135d1ad32917eea2547d`。
- **边界**：本次只做本地版本保护。没有新建远端仓库，没有推送到上游 `MARUSimulator` 仓库，也没有改动私有归档库 `usv-platform-archive`。

## 2. 仓库关系

- **根仓库**：位于 `$HOME/usv-projects/usv-platform/`。
  - 追踪源码、配置、测试、文档和小型训练产物。
  - 不纳入 `unity/usv-sim/`，因为该目录本身已是独立 Git 仓库。
- **Unity 独立仓库**：位于 `$HOME/usv-projects/usv-platform/unity/usv-sim/`。
  - `origin` 仍为 `https://github.com/MARUSimulator/marus2-example.git`。
  - 上游 `main` 保持在 `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06`。
  - 本项目自研内容保存在本地分支 `local/usv-baseline`。
- **子模块**：`unity/usv-sim/` 含 10 个子模块。
  - 其中 `marus2-core` 与 `marus2-sensors-grpc` 的本项目适配，分别保存在各自的本地分支 `local/usv-baseline`。
  - 其余 8 个子模块在盘点时工作区干净。
- **私有归档库**：`NingWangDMU/usv-platform-archive` 继续保存已封存的阶段产物，不作为这 4 个本地仓库的推送目标。

## 3. 根仓库本地基线

- **时间**：2026-12-30 23:09:03，北京时间（Asia/Shanghai）【本机实测】。
- **提交**：`ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c`。
- **分支**：`main`。
- **说明**：`Initialize local main baseline for usv-platform root`。
- **作者**：`Ning Wang <n.wang.dmu.cn@gmail.com>`。
- **追踪数量**：`441` 个文件，其中已有文件 `440` 个，另加根目录 `.gitignore`。
- **远端**：`0`。
- **工作区**：提交后 `status` 为 `0` 行。
- **完整性**：提交前快照复核为 `440/440 ok`【本机实测】。
- **`.gitignore`**：`1679` 字节，SHA-256 `57023623b3f0acdb891427672a9a314f62d813de19eaa864483fa9790391a9d9`【本机实测】。
- **体积**：已追踪集合共 `33,690,742` 字节，其中已有 `440` 个文件为 `33,689,063` 字节。
- **最大单文件**：`docs/m0-segment-d-captures/screen-2.png`，`1,430,285` 字节。超过 10 MB 的已追踪文件为 `0`。

### 3.1 根仓库追踪范围

- `artifacts/`：`200` 个文件。
- `docs/`：`3` 个文件。
- `sandbox/`：`101` 个文件，保留源码、说明与校验和。
- `training/`：`66` 个文件。
- `config/`：`25` 个文件。
- `ros2_ws/src/`：`23` 个文件。
- `tests/`：`15` 个文件。
- `scripts/`：`6` 个文件。
- `tools/`：`1` 个文件。
- `.gitignore`：`1` 个文件。

### 3.2 根仓库排除范围

- `unity/usv-sim/`：保持独立仓库，根仓库不纳入。
- `logs/`、`results/`、`backups/`。
- `ros2_ws/build/`、`ros2_ws/install/`、`ros2_ws/log/`。
- `*.mcap`、`*.db3`、`*.bag`。
- `*.zip`、`*.tar.gz`、`*.tgz`。
- `__pycache__/` 与 `*.pyc`。
- `sandbox/` 下的 `logs/`、`step1_output/`。
- `ProfilerCaptures/`、`Library/` 等 Unity 生成目录。这些目录位于被整体排除的 `unity/usv-sim/` 内。

## 4. Unity 独立仓库本地基线

- **时间**：2026-12-31 00:30:06，北京时间（Asia/Shanghai）【本机实测】。
- **提交**：`2b126f2baced1bd7ba887f1d4cd1e33a990e51e9`。
- **分支**：`local/usv-baseline`。
- **说明**：`Initialize local USV baseline assets and submodule pointers`。
- **作者**：`Ning Wang <n.wang.dmu.cn@gmail.com>`。
- **提交规模**：`210` 项，`+22,825 / -2` 行【本机实测】。
- **上游 `main`**：仍为 `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06`【本机实测】。
- **提交后状态**：`6` 行，全部是未纳入本次提交的上游资产改动；未跟踪文件为 `0`【本机实测】。
- **完整性**：提交前快照复核为 `223/223 ok`【本机实测】。
  - 快照覆盖子模块改动文件、6 个上游资产，以及本次纳入的自研文件。
  - 快照文件：`$HOME/下载/usv_unity_baseline_sha256.txt`。

### 4.1 纳入本地基线的自研内容

- `Assets/Usv/`：盘点时为 `195` 个文件，`503,524` 字节，覆盖 M1 至 M16 的自研代码、场景与预制体【本机实测】。
- `Assets/Usv.meta`。
- 阶段验收场景与预制体：
  - `Assets/Scenes/ExampleScene_Phase1SurgeClosedLoop.unity` 及其 `.meta`。
  - `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity` 及其 `.meta`。
  - `Assets/Scenes/ExampleScene_TfPersistAcceptance.unity` 及其 `.meta`。
  - `Assets/Prefabs/marus_boat_tf_persist.prefab` 及其 `.meta`。
- 目录元数据：`Assets/InternalOnly.meta`、`Assets/ThirdParty.meta`、`Assets/ThirdParty/Apache.meta`。
- `.gitignore` 追加的本地排除规则。
- 两个子模块的新指针：`marus2-core` 指向 `d52b25756b565a27c7d5600e84435b3582cf31c5`，`marus2-sensors-grpc` 指向 `396e7119989f48e641f5135d1ad32917eea2547d`。

### 4.2 Unity 仓库排除与保留项

- **`ProfilerCaptures/`**：盘点时 `12` 个文件，`20,335,134,039` 字节，其中 3 个 `.data` 各约 6.3 GiB【本机实测】。
  - 盘点时该目录未被忽略。
  - 本地基线在 `.gitignore` 末尾追加 `/ProfilerCaptures/`，避免写入 Git。
- **备份文件**：追加 `*.bak`、`*.bak-*`、`*.bak-*.meta`。
  - 未纳入 `Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity.bak-20261204-124051` 及其 `.meta`。
- **6 个上游资产改动**：保留在磁盘上，未纳入本地基线提交【本机实测】。
  - 已从暂存区移出、工作区仍显示修改的 5 个贴图：
    - `Assets/Models/markers/textures/bijela_zarulja3.JPG`
    - `Assets/Models/markers/textures/crna.JPG`
    - `Assets/Models/markers/textures/metal2.JPG`
    - `Assets/Models/markers/textures/solarni.JPG`
    - `Assets/Models/markers/textures/zuta.JPG`
  - 未暂存的地形：`Assets/Models/terrain/island_terrain.asset`。
  - 这 5 个 `.JPG` 在 `HEAD` 中为 `129–130` 字节，符合 LFS 指针大小；工作区是 `8–18 KB` 的图片内容。本次没有打印指针正文。`island_terrain.asset` 的 `HEAD` 与工作区大小均为 `1,958,988` 字节【本机实测】。
  - 这些改动的来源【未验证】。本次不回滚、不覆盖磁盘文件。

## 5. 两个子模块本地基线

### 5.1 `marus2-core`

- **提交**：`d52b25756b565a27c7d5600e84435b3582cf31c5`。
- **分支**：`local/usv-baseline`。
- **说明**：`Initialize local USV baseline adaptations in marus2-core`。
- **规模**：`9` 个文件，`+1,205 / -19` 行【本机实测】。
- **修改**：`Runtime/Actuators/Thruster.cs`、`Runtime/Actuators/ThrusterController.cs`、`Runtime/BoatPhysics/BoatPhysics.cs`、`Runtime/Core/SensorStreamer.cs`。
- **新增**：`Runtime/Recording.meta`、`Runtime/Recording/UsvMotionRecorder.cs`、`Runtime/Recording/UsvMotionRecorder.cs.meta`、`Runtime/Recording/UsvStepLog.cs`、`Runtime/Recording/UsvStepLog.cs.meta`。
- **未纳入**：`Runtime/Actuators/Thruster.cs.bak` 及其 `.meta`。排除规则写在该子模块的 `.git/info/exclude`，未改上游 `.gitignore`。
- **提交后工作区**：`0` 行【本机实测】。
- **`origin`**：`https://github.com/MARUSimulator/marus2-core.git`，未推送。

### 5.2 `marus2-sensors-grpc`

- **提交**：`396e7119989f48e641f5135d1ad32917eea2547d`。
- **分支**：`local/usv-baseline`。
- **说明**：`Initialize local USV baseline adaptation in marus2-sensors-grpc`。
- **规模**：`1` 个文件，`Runtime/DvlGrpc.cs`，`+7` 行【本机实测】。
- **提交后工作区**：`0` 行【本机实测】。
- **`origin`**：`https://github.com/MARUSimulator/marus2-sensors-grpc.git`，未推送。

## 6. 日常维护约定

以下为【方案建议】，不是已经执行的新操作。

- **根仓库**：继续在 `main` 上提交源码、配置、测试、文档和小型训练产物。
  - 不把 `unity/usv-sim/`、`logs/`、`results/`、`*.mcap` 和构建缓存加入根仓库。
- **Unity 仓库**：本项目改动继续提交到 `local/usv-baseline`。
  - 不把本地分支推送到 `MARUSimulator` 的 `origin`。
  - 不改写上游 `main`。
- **子模块**：`marus2-core` 与 `marus2-sensors-grpc` 的适配先在各自的 `local/usv-baseline` 提交，再在 `unity/usv-sim/` 更新子模块指针。
- **大文件**：`ProfilerCaptures/`、`Library/`、`*.mcap` 和运行日志继续留在本机。已封存阶段产物继续使用私有归档库。
- **6 个上游资产**：在单独决定之前，保持未提交状态，也不回滚磁盘文件。
- **远端备份**：尚未建立。若以后需要异地备份，应另建独立私有仓库，不公开，不覆盖 `usv-platform-archive`，也不推回上游 MARUS 仓库。
- **路径**：根仓库已追踪集合中有 `35` 个文件含本机主目录绝对路径，其中 `artifacts/` 下 `34` 个训练 JSON，`training/` 下 `1` 个 `.py`【本机实测】。这些文件适合留在本地或严格私有仓库。

## 7. 验证边界

- **已核对**【本机实测】：
  - 根仓库本地基线 `441` 个追踪文件，`440/440 ok`，远端 `0`。
  - Unity 本地基线 `210` 项，`223/223 ok`。
  - 两个子模块本地提交后工作区干净。
  - 根仓库提交 `ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c` 在 Unity 本地基线完成后仍保持干净。
- **未做**：
  - 没有推送任何远端。
  - 没有为这 4 个本地仓库建立私有远端。
  - 没有提交那 6 个上游资产改动。
  - 没有重启 Unity Play，也没有启动 ROS 2。
- **仍【未验证】**：
  - 这 4 个本地基线在另一台机器上的克隆与检出。
  - 6 个上游资产改动的来源，以及它们是否需要纳入后续提交。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-31，北京时间（Asia/Shanghai，UTC+8）<br>
· **状态**：本地基线已收口，均未推送远端。<br>
· **范围**：只记录 2026-12-30 至 2026-12-31 的本地 Git 基线，不改变既有里程碑结论。
