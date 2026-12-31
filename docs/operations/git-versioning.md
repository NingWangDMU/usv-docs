---
title: 全工程 Git 本地版本化记录
parent: 运行与验收
nav_order: 22
last_modified_date: 2026-12-31
description: 主工程根仓库与 unity/usv-sim/ 独立仓库、两个子模块的 Git 基线、私有备份核验与异地恢复指南。根仓库在 main，Unity 独立仓库和两个子模块在 local/usv-baseline，4 个基线均已推送至私有仓库。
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
- **结论**：主工程的 4 个本地 Git 基线均已备份到独立的私有 GitHub 仓库，远端分支提交号与本地一致【本机实测】【盒上核对】。
  - 建立本地基线时，4 个基线尚未推送，根仓库没有配置远端【本机实测】【用户确认】。
  - 当前根仓库以 `origin` 指向私有仓库；Unity 独立仓库和两个子模块以 `private` 指向各自私有仓库，并保留原有上游 `origin`。
  - 本次没有向任何上游 `MARUSimulator` 仓库推送。
- **基线提交**：
  - 根仓库 `$HOME/usv-projects/usv-platform/`：分支 `main`，提交 `ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c`。
  - Unity 独立仓库 `$HOME/usv-projects/usv-platform/unity/usv-sim/`：分支 `local/usv-baseline`，提交 `2b126f2baced1bd7ba887f1d4cd1e33a990e51e9`。
  - 子模块 `marus2-core`：分支 `local/usv-baseline`，提交 `d52b25756b565a27c7d5600e84435b3582cf31c5`。
  - 子模块 `marus2-sensors-grpc`：分支 `local/usv-baseline`，提交 `396e7119989f48e641f5135d1ad32917eea2547d`。
- **边界**：第 3 至 5 节保留建立本地基线时的记录。
  - 建立本地基线时只做了本地版本保护，当时没有新建远端仓库。
  - 后续私有备份没有改动私有归档库 `usv-platform-archive`，详见第 8 至 9 节。
  - 第 10 节的异地克隆恢复尚未在新机器实测【方案建议】【未验证】。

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
- **远端**：`0`（建立本地基线时；当前远端见第 8 节）。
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
- **远端备份**：已为 4 个代码仓库建立独立私有仓库，详见第 8 节【本机实测】【盒上核对】。
  - 后续备份继续保持私有，不覆盖 `usv-platform-archive`，也不推回上游 MARUS 仓库【方案建议】。
- **路径**：根仓库已追踪集合中有 `35` 个文件含本机主目录绝对路径，其中 `artifacts/` 下 `34` 个训练 JSON，`training/` 下 `1` 个 `.py`【本机实测】。这些文件适合留在本地或严格私有仓库。

## 7. 验证边界

- **范围**：本节记录建立本地基线时的核验结果；后续私有备份见第 8 至 9 节。
- **已核对**【本机实测】：
  - 根仓库本地基线 `441` 个追踪文件，`440/440 ok`，远端 `0`。
  - Unity 本地基线 `210` 项，`223/223 ok`。
  - 两个子模块本地提交后工作区干净。
  - 根仓库提交 `ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c` 在 Unity 本地基线完成后仍保持干净。
- **未做**：
  - 没有提交那 6 个上游资产改动。
  - 没有重启 Unity Play，也没有启动 ROS 2。
- **建立本地基线时未做、之后已完成**：
  - 为这 4 个本地仓库建立私有远端，并推送各自的基线分支，见第 8 节。
- **仍【未验证】**：
  - 这 4 个本地基线在另一台机器上的克隆与检出。
  - 6 个上游资产改动的来源，以及它们是否需要纳入后续提交。

## 8. GitHub 6 仓分层归档总览

- **时间**：以下推送时间均为北京时间（Asia/Shanghai）。
- **核对结果**：6 个仓库的可见性、Pages 开关，以及 4 个私有代码仓库的分支提交号已在 GitHub 侧核对【盒上核对】。
- **分层关系**：
  - 公开文档层：1 个公开文档站。
  - 阶段封存层：1 个私有阶段封存仓。
  - 工程代码层：4 个私有代码仓库，包括根工程仓、Unity 仿真主仓和 2 个子模块仓。

| 序号 | 仓库 | 用途 | 可见性与 Pages | 当前备份状态 |
| --- | --- | --- | --- | --- |
| 1 | `usv-docs` | 公开文档站 | 公开，Pages 已开启 | 承载公开记录与指南 |
| 2 | `usv-platform-archive` | 阶段封存仓 | 私有，Pages 关闭 | 本次未改动 |
| 3 | `usv-platform` | 根工程代码仓 | 私有，Pages 关闭 | `main` 与本地一致 |
| 4 | `usv-unity-sim` | Unity 仿真主仓 | 私有，Pages 关闭 | `local/usv-baseline` 与本地一致 |
| 5 | `marus2-core-usv` | 子模块仓 | 私有，Pages 关闭 | `local/usv-baseline` 与本地一致 |
| 6 | `marus2-sensors-grpc-usv` | 子模块仓 | 私有，Pages 关闭 | `local/usv-baseline` 与本地一致 |

- **[NingWangDMU/usv-docs](https://github.com/NingWangDMU/usv-docs)**：
  - **用途**：公开文档站，承载公开运维记录、验证摘要与恢复指南。
  - **访问**：公开，Pages 已开启，站点为 [https://ningwangdmu.github.io/usv-docs/](https://ningwangdmu.github.io/usv-docs/)【盒上核对】。
- **[NingWangDMU/usv-platform-archive](https://github.com/NingWangDMU/usv-platform-archive)**：
  - **用途**：私有阶段封存仓，保留云电脑沙箱源码、补丁与阶段记录。
  - **访问**：私有，Pages 关闭【盒上核对】。
  - **状态**：本次未改动；最近推送为 2026-12-30 21:04:27，北京时间（Asia/Shanghai）【盒上核对】。
- **[NingWangDMU/usv-platform](https://github.com/NingWangDMU/usv-platform)**：
  - **用途与路径**：私有根工程代码仓，对应 `$HOME/usv-projects/usv-platform/`。
  - **访问**：私有，Pages 关闭【盒上核对】。
  - **分支与提交**：`main` = `ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c`【盒上核对】。
  - **推送时间**：2026-12-31 13:39:59，北京时间（Asia/Shanghai）。
  - **内容**：`441` 个追踪文件；`unity/usv-sim/` 是独立仓库，不在根仓库中。
  - **本机远端**：`origin`。
- **[NingWangDMU/usv-unity-sim](https://github.com/NingWangDMU/usv-unity-sim)**：
  - **用途与路径**：私有 Unity 仿真主仓，对应 `$HOME/usv-projects/usv-platform/unity/usv-sim/`。
  - **访问**：私有，Pages 关闭【盒上核对】。
  - **分支与提交**：`local/usv-baseline` = `2b126f2baced1bd7ba887f1d4cd1e33a990e51e9`【本机实测】【盒上核对】。
  - **推送时间**：2026-12-31 17:46:30，北京时间（Asia/Shanghai）。
  - **历史与 LFS**：取消浅克隆后共 `37` 个提交；推送时上传 `14/14` 个 LFS 对象，共 `39 MB`【本机实测】。
  - **本机远端**：`private`。
  - **上游**：`origin` 保持 `MARUSimulator/marus2-example`，未推送。
- **[NingWangDMU/marus2-core-usv](https://github.com/NingWangDMU/marus2-core-usv)**：
  - **用途与路径**：私有子模块仓，对应 `$HOME/usv-projects/usv-platform/unity/usv-sim/Assets/marus2-modules/marus2-core/`。
  - **访问**：私有，Pages 关闭【盒上核对】。
  - **分支与提交**：`local/usv-baseline` = `d52b25756b565a27c7d5600e84435b3582cf31c5`【本机实测】【盒上核对】。
  - **推送时间**：2026-12-31 17:32:18，北京时间（Asia/Shanghai）。
  - **LFS**：推送时上传 `8/8` 个 LFS 对象，共 `15 MB`【本机实测】。
  - **本机远端**：`private`。
  - **上游**：`origin` 保持 `MARUSimulator/marus2-core`，未推送。
- **[NingWangDMU/marus2-sensors-grpc-usv](https://github.com/NingWangDMU/marus2-sensors-grpc-usv)**：
  - **用途与路径**：私有子模块仓，对应 `$HOME/usv-projects/usv-platform/unity/usv-sim/Assets/marus2-modules/marus2-sensors-grpc/`。
  - **访问**：私有，Pages 关闭【盒上核对】。
  - **分支与提交**：`local/usv-baseline` = `396e7119989f48e641f5135d1ad32917eea2547d`【本机实测】【盒上核对】。
  - **推送时间**：2026-12-31 17:32:23，北京时间（Asia/Shanghai）。
  - **LFS**：`0` 个 LFS 对象。
  - **本机远端**：`private`。
  - **上游**：`origin` 保持 `MARUSimulator/marus2-sensors-grpc`，未推送。

## 9. 远端推送认证与排障记录

### 9.1 SSH 认证

- **认证方式**：Ubuntu 本机已配置 SSH 密钥，以 `NingWangDMU` 认证 GitHub【本机实测】【盒上核对】。
- **凭据边界**：未将真实凭据写入 `.git/config`【本机实测】【盒上核对】。

### 9.2 `marus2-core` 旧历史 LFS 对象缺失

- **第一次推送**：在本机客户端即停止【本机实测】。
  - 本地缺少上游旧历史引用的 LFS 对象 `214e0a0014cb8b7f6633074ae364d82b6638e1f085c8ef4b5ff6338498765b2b`。
- **第二次推送**：客户端临时启用 `-c lfs.allowincompletepush=true` 后，被 GitHub 服务端拒绝【本机实测】【盒上核对】。
  - 上传了当前检出所需的 `1/8` 个对象（`MathNet.Numerics.dll`）。
  - 跳过了 7 个旧历史缺失对象。
  - GitHub 服务端 `pre-receive` 钩子以 `GH008` 拒绝该推送。
- **第三次推送**：先执行 `git lfs fetch --all origin`，从上游只读补齐本地 LFS 缓存，再向 `private` 推送【本机实测】【盒上核对】。
  - 完成 `8/8` 个 LFS 对象、共 `15 MB` 的上传。
  - `local/usv-baseline` 分支推送完成。

### 9.3 `unity/usv-sim` 浅克隆与旧历史 LFS 对象缺失

- **现象**：首次推送触发远端解包报错 `did not receive expected object 9a19f76f8c73e5f94bc22dafa8a05db29594debb`【本机实测】【盒上核对】。
  - 该仓库原为浅克隆，截断于 `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06`。
  - 本地缺少该提交的父提交 `9a19f76f8c73e5f94bc22dafa8a05db29594debb`。
- **补全历史**：执行 `git fetch --unshallow origin`【本机实测】。
  - 补拉 `76.25 KiB`，补全后共 `37` 个提交。
  - 补全历史后的推送在本地停止，因为旧历史中还有 1 个未缓存的 LFS 对象。
- **补全 LFS**：执行 `git lfs fetch --all origin`，补齐 `1` 个 `1.9 MB` 的旧历史对象【本机实测】。
- **结果**：共上传 `14/14` 个 LFS 对象、`39 MB`，`local/usv-baseline` 分支推送完成【本机实测】【盒上核对】。
- **工作区**：本机工作区状态保持 `6` 行，未提交的上游资产未变【本机实测】。

## 10. 异地克隆与恢复步骤

- **状态**：尚未在新机器实测异地克隆恢复【方案建议】【未验证】。
- **执行约定**【方案建议】：
  - 仅在新机器上尚未存在目标目录时执行，不覆盖已有目录。
  - 按步骤逐段执行；若命令报错或 `HEAD` 与本页记录不一致，停在当前步骤核对。
  - 若私有仓库的分支以后出现新提交，以下检出命令得到的 `HEAD` 可能不同，应先核对再继续。

### 10.1 准备环境【方案建议】【未验证】

- **系统**：Ubuntu 24.04。
- **工具**：安装 Git 与 Git LFS，并启用 Git LFS。
- **认证**：准备已获授权访问 `NingWangDMU` 私有仓库的 SSH 密钥。
  - 不要把私钥或其他真实凭据写入 `.git/config`。

```bash
sudo apt update
sudo apt install git git-lfs openssh-client
git lfs install
git --version
git lfs version
ssh -T git@github.com
```

- **预期现象**：两条版本命令显示 Git 与 Git LFS 版本；SSH 认证结果应为 `NingWangDMU` 用户。

### 10.2 步骤 1：克隆根工程仓【方案建议】【未验证】

```bash
(
  R="$HOME/usv-projects/usv-platform"
  if [ -e "$R" ]; then
    echo "STOP: target directory already exists"
  elif mkdir -p "$HOME/usv-projects" \
    && git clone --branch main git@github.com:NingWangDMU/usv-platform.git "$R" \
    && git -C "$R" checkout main; then
    git -C "$R" rev-parse HEAD
    git -C "$R" ls-files | wc -l
    if [ "$(git -C "$R" rev-parse HEAD)" != "ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c" ]; then
      echo "STOP: unexpected usv-platform HEAD"
    fi
  else
    echo "STOP: restore usv-platform failed"
  fi
)
```

- **核对**：`HEAD` 应为 `ee8d67f379cc819a9e2fdde7fb2b6cc1b371994c`，追踪文件数应为 `441`。
- **远端**：保留 `origin` 指向 `NingWangDMU/usv-platform`。

### 10.3 步骤 2：克隆 Unity 仿真主仓【方案建议】【未验证】

```bash
(
  R="$HOME/usv-projects/usv-platform"
  U="$R/unity/usv-sim"
  if [ -e "$U" ]; then
    echo "STOP: target directory already exists"
  elif mkdir -p "$R/unity" \
    && git clone --branch local/usv-baseline git@github.com:NingWangDMU/usv-unity-sim.git "$U" \
    && git -C "$U" checkout local/usv-baseline \
    && git -C "$U" lfs pull origin \
    && git -C "$U" lfs fetch --all origin \
    && git -C "$U" lfs fsck; then
    git -C "$U" rev-parse HEAD
    git -C "$U" lfs ls-files
    if [ "$(git -C "$U" rev-parse HEAD)" != "2b126f2baced1bd7ba887f1d4cd1e33a990e51e9" ]; then
      echo "STOP: unexpected usv-unity-sim HEAD"
    fi
  else
    echo "STOP: restore usv-unity-sim failed"
  fi
)
```

- **克隆方式**：使用普通克隆，不加 `--depth`，也不加 `--recurse-submodules`。
- **核对提交**：`HEAD` 应为 `2b126f2baced1bd7ba887f1d4cd1e33a990e51e9`。
- **核对 LFS**：
  - `git lfs pull` 下载当前提交的 LFS 文件并更新工作区；`git lfs fetch --all origin` 补齐历史 LFS 缓存。
  - `git lfs ls-files` 输出中，对象编号后的 `*` 表示本地已有该 LFS 对象，`-` 表示该对象未下载。
  - `git lfs fsck` 不应报错，终端也不应出现 `STOP`。
  - 第 8 节的 `14/14` 包含旧历史对象，当前提交的 `git lfs ls-files` 数量不一定等于 `14`。
- **可选双远端**：若需沿用原机的双远端约定，将克隆生成的 `origin` 重命名为 `private`，再把 `origin` 指向上游。

```bash
(
  U="$HOME/usv-projects/usv-platform/unity/usv-sim"
  if git -C "$U" remote rename origin private \
    && git -C "$U" remote add origin https://github.com/MARUSimulator/marus2-example.git; then
    git -C "$U" remote -v
  else
    echo "STOP: configure usv-unity-sim remotes failed"
  fi
)
```

### 10.4 步骤 3：从私有仓恢复两个子模块【方案建议】【未验证】

- **恢复方式**：直接从两个私有仓分别克隆。
  - Unity 主仓的 `.gitmodules` 仍指向公开上游地址，不包含本项目的本地分支提交【盒上核对】。
  - 不要先执行 `git submodule update --init --recursive`，否则会按公开上游获取这两个子模块，无法得到本项目的适配提交。

```bash
(
  U="$HOME/usv-projects/usv-platform/unity/usv-sim"
  C="$U/Assets/marus2-modules/marus2-core"
  S="$U/Assets/marus2-modules/marus2-sensors-grpc"
  if { [ -e "$C" ] && [ -n "$(ls -A "$C" 2>/dev/null)" ]; } \
    || { [ -e "$S" ] && [ -n "$(ls -A "$S" 2>/dev/null)" ]; }; then
    echo "STOP: submodule target is not empty"
  elif ! mkdir -p "$U/Assets/marus2-modules" \
    || ! git clone --branch local/usv-baseline git@github.com:NingWangDMU/marus2-core-usv.git "$C" \
    || ! git -C "$C" checkout local/usv-baseline \
    || ! git -C "$C" lfs pull origin \
    || ! git -C "$C" lfs fetch --all origin \
    || ! git -C "$C" lfs fsck; then
    echo "STOP: restore marus2-core failed"
  elif ! git clone --branch local/usv-baseline git@github.com:NingWangDMU/marus2-sensors-grpc-usv.git "$S" \
    || ! git -C "$S" checkout local/usv-baseline; then
    echo "STOP: restore marus2-sensors-grpc failed"
  else
    echo "CORE_HEAD: $(git -C "$C" rev-parse HEAD)"
    echo "SENSORS_HEAD: $(git -C "$S" rev-parse HEAD)"
    git -C "$C" lfs ls-files
    git -C "$U" ls-tree HEAD -- Assets/marus2-modules/marus2-core Assets/marus2-modules/marus2-sensors-grpc
    if [ "$(git -C "$C" rev-parse HEAD)" != "d52b25756b565a27c7d5600e84435b3582cf31c5" ] \
      || [ "$(git -C "$S" rev-parse HEAD)" != "396e7119989f48e641f5135d1ad32917eea2547d" ]; then
      echo "STOP: unexpected submodule HEAD"
    fi
  fi
)
```

- **核对 `marus2-core`**：
  - `HEAD` 应为 `d52b25756b565a27c7d5600e84435b3582cf31c5`。
  - `git lfs ls-files` 中列出的当前文件应为已下载的 LFS 对象，`git lfs fsck` 不应报错。
- **核对 `marus2-sensors-grpc`**：
  - `HEAD` 应为 `396e7119989f48e641f5135d1ad32917eea2547d`。
  - 该仓库没有 LFS 对象。
- **核对指针**：上述两个提交号应分别与 Unity 主仓 `HEAD` 中记录的子模块指针一致。
- **可选双远端**：两个子模块同样可按需配置 `private` 与上游 `origin`。

```bash
(
  U="$HOME/usv-projects/usv-platform/unity/usv-sim"
  C="$U/Assets/marus2-modules/marus2-core"
  S="$U/Assets/marus2-modules/marus2-sensors-grpc"
  if ! git -C "$C" remote rename origin private \
    || ! git -C "$C" remote add origin https://github.com/MARUSimulator/marus2-core.git; then
    echo "STOP: configure marus2-core remotes failed"
  elif ! git -C "$S" remote rename origin private \
    || ! git -C "$S" remote add origin https://github.com/MARUSimulator/marus2-sensors-grpc.git; then
    echo "STOP: configure marus2-sensors-grpc remotes failed"
  else
    git -C "$C" remote -v
    git -C "$S" remote -v
  fi
)
```

- **其余 8 个子模块**：不在上述 4 个私有代码仓中，仍依赖公开上游。
  - 需要完整运行 Unity 工程时，应按 Unity 主仓记录的指针，从公开上游单独恢复其余 8 个子模块。
  - 后续更新子模块时，应明确列出其余子模块的路径，避免影响这两个已恢复的子模块。

```bash
(
  U="$HOME/usv-projects/usv-platform/unity/usv-sim"
  M="Assets/marus2-modules"
  if ! git -C "$U" submodule update --init --recursive -- \
    "$M/marus2-proto" \
    "$M/marus2-sensors" \
    "$M/marus2-communications" \
    "$M/marus2-communications-grpc" \
    "$M/marus2-data-generation" \
    "$M/marus2-visualization" \
    "$M/marus2-visualization-grpc" \
    "$M/marus2-metocean"; then
    echo "STOP: restore remaining submodules failed"
  fi
)
```

### 10.5 步骤 4：恢复边界【方案建议】【未验证】

- **未入库项**：以下内容无法仅靠克隆 4 个私有代码仓恢复。
  - Unity Editor 本身：需在新机器另行安装；该基线的 `ProjectSettings/ProjectVersion.txt` 记录版本为 `6000.5.11f1`。
  - `Library/`：Unity 生成的缓存目录。
  - `Logs/`：运行日志。
  - `ProfilerCaptures/`：性能采集数据。
  - `*.mcap`：录制数据。
  - 大体积训练或结果输出。
  - 6 个未提交的上游资产改动：5 个贴图和 `Assets/Models/terrain/island_terrain.asset`，详见第 4.2 节。
- **其他未迁移内容**：
  - 子模块中只写在 `.git/info/exclude` 的本地排除规则不会随克隆迁移，例如 `marus2-core` 的本地排除规则，见第 5.1 节。
  - 其余排除范围见第 3.2 节与第 4.2 节。
- **补充处理**：需要上述数据时，应从原机另行复制到新机器，例如先将独立备份文件放到 `$HOME/下载/`，核对后再恢复。
- **运行状态**：新机器上的 Unity 打开、ROS 2 通信与仿真运行均【未验证】。

{: .metadata }
**页面元数据**：文档整理日期 2026-12-31，北京时间（Asia/Shanghai，UTC+8）<br>
· **状态**：本地基线与 4 仓私有备份已收口并完成远端复核；异地恢复待实测。<br>
· **范围**：记录 2026-12-30 至 2026-12-31 的本地 Git 基线与私有远端备份，以及尚未实测的异地恢复方案，不改变既有里程碑结论。
