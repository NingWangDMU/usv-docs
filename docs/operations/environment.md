---
title: 环境与工程锁定
parent: 运行与验收
nav_order: 1
last_modified_date: 2026-11-30
---

# 环境与工程锁定
{: .no_toc }

## 目录
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 锁定版本

| 组件 | 版本 / 提交 | 备注 |
| --- | --- | --- |
| 操作系统 | Ubuntu 24.04 | 原运行说明中曾写作 Ubuntu 24.04.5 LTS；此处与统一基线保持「24.04」 |
| Unity Editor | 6000.5.11f1 | 与 ProjectVersion.txt 一致 |
| MARUS2 示例工程 | `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06` | 含子模块与 LFS。该值是主工程仓库 HEAD 的记录 |
| ROS 2 | Jazzy（ros-jazzy-ros-base） | 临时 `source`，不把本页写成已改 `.bashrc` |
| `marus2_ros_adapter` | `7af7a0b492bb8c55948a2c839a9f077b7cfe4173` | 这是适配器**源码仓库**的记录提交，不是整个工作区的 HEAD。原说明记有 colcon 构建成功 |
| `uuv_sensor_msgs` | `afd677faeaf0f4909e069ad17c9ee34e9a670bae` | 原说明记为 ros2 分支；同样不是工作区 HEAD |

{: .warning }
> **许可证边界（2026-11-29）**
>
> - 已完成开源许可证只读盘点与三类分类。
> - **仍不得**：把全部子模块和资源统一标成同一许可证，也不得写成许可证已通过或可无条件再分发。
> - **已明确**：官方模块根 LICENSE 多为同一份 Apache-2.0（须保留声明），`uuv_sensor_msgs` 为 BSD。
> - **仍有缺口**：`marus2-proto` 与部分资产；Unity / HDRP 受引擎许可约束。
> - **详见**：[已有验证结果 §开源许可证审计]({% link docs/operations/verification.md %}#开源许可证审计)。
> - **首次复现**：按工程锁定版本，不升级 Unity 或相关包。

下列提交与已发布锁定一致。各次第 0 段只读核对**不是**新的锁定，也不是重新扫描整个工作区 HEAD，更不是许可证已验收或记录器已修好：

| 日期与工作包 | 结果 |
| --- | --- |
| 2026-11-25 GNSS 第 0 段 | 本机只读核对，下列提交与已发布锁定一致 |
| 2026-11-26 23:55:29 PST（合 2026-11-27 15:55:29 Asia/Shanghai（UTC+8）），IMU / LiDAR / TF 第 0 段 | 再次只读核对同一组完整提交：`ERRCOUNT=0`、`WARNCOUNT=0`，17 项核心文件全部 `HASH_OK`，13 个指定路径全部 `GIT_CLEAN`，当时 `PORT_30052 NO_LISTEN` |
| 2026-11-29 00:18:47 PST（合 2026-11-29 16:18:47 Asia/Shanghai（UTC+8）），开源许可证第 0 段 | 再次只读核对同一组完整提交，以及示例工程钉住的其余子模块与 `uuv_sensor_msgs`：`ERRCOUNT=0`、`WARNCOUNT=1`，Editor 未打开 |
| 2026-11-29 17:50:07 PST（合 2026-11-30 09:50:07 Asia/Shanghai（UTC+8）），对称持续施力第 0 段 | 再次只读核对同一组完整提交：`ERRCOUNT=0`、`WARNCOUNT=2`（example 工作树脏、core 1153 记录钩子脏，只记录、不自动改） |

| 仓库 | 提交 |
| --- | --- |
| 示例工程（同上） | `0f9ec3f8a4a30126bcbed8ddbf90800fafa33f06` |
| `marus2-core` | `747bcee11adfa0f4bbd60db698b24794ab5581c8` |
| `marus2-sensors` | `c88714d750d0b0d99dcfde77694ec5f37d407ec5` |
| `marus2-sensors-grpc` | `485146512c8011a1586570d635e8f240ee43f667` |
| `marus2-proto` | `807af27a08b242748232c6ef87f0d68a675d2040` |
| `marus2_ros_adapter`（同上） | `7af7a0b492bb8c55948a2c839a9f077b7cfe4173` |

---

## 工程结构（关键部分）

下列目录摘自既有运行说明，并补记 2026-11-25 另存的测试场景。这不是一次新的全仓库扫描。

```
marus2-example/
├── Assets/Scenes/ExampleScene.unity
├── Assets/Scenes/ExampleScene_Stage1MotionAcceptance.unity
└── Assets/marus2-modules/marus2-core/Runtime/
    ├── Ros/RosConnection.cs              # gRPC 客户端
    ├── Controllers/
    │   ├── AUVRosController.cs           # ROS 推进指令入口
    │   └── ASVPrimitiveController.cs     # 本地键盘直接改 Transform
    └── Actuators/
        ├── Thruster.cs
        └── ThrusterController.cs         # 求值与施力路径
```

`ExampleScene_Stage1MotionAcceptance.unity` 是 2026-11-25 由 `ExampleScene` **另存**得到的独立测试场景。

- **原场景未覆盖保存**：原 `ExampleScene` 没有被这次验收、其后的 GNSS 核验、同日晚间的推进与转向三次会话、2026-11-26 至 2026-11-27 的 IMU / LiDAR / TF 会话（含方案 A），或 2026-11-30 的对称持续施力三次会话覆盖保存。
- **测试场景改动**：该测试场景中仅关闭了 `marus_boat` 上的 `ASV Primitive Controller`，并且没有对 Prefab 执行 Apply。
- **第 0 段哈希**：
  - 测试场景 SHA256 为 `bf9b90fe917277b916c7772bf9ad08f1c5cd6e521a1bf7399796851676106c4a`；
  - 官方 `marus_boat.prefab` SHA256 为 `e6c360556aa27b0db5aa16b2189f02407840d0b9542a8404e833065828ae56b7`；
  - 方案 A 收尾时这两个哈希仍一致。
- **详见**：[源码与状态限定]({% link docs/issues/code-status.md %}#测试场景与原场景边界)。

---

## 环境变量占位符说明

文档中使用以下占位符表示本地路径：

| 占位符 | 说明 |
|:-------|:-----|
| `$PROJECT_PATH` | Unity工程根目录 |
| `$ROS2_WS` | ROS 2工作空间目录 |
| `$BACKUP_PATH` | 本地备份目录 |
| `$MARUS_EXAMPLE` | 示例工程根目录。本机默认对应 `$HOME/usv-projects/marus2-example`，与上文 `$PROJECT_PATH` 在本工程中指同一处 |

步骤记录器 `UsvStepLog` 的 CSV 写在 `Application.persistentDataPath/usv-records`。

- **本机路径**：2026-11-25 在本机示例工程中，该目录对应 `$HOME/.config/unity3d/LABUST/marus2-example/usv-records`。这是实测路径，不是新功能。
- **GNSS**：该次 GNSS 核验没有打开 Recording，也没有把经纬高写入步骤记录 CSV。
- **推进与转向**：同日晚间的推进与转向三次会话在同一目录写下了三份新的步骤记录 CSV。
- **IMU / LiDAR / TF**：2026-11-26 至 2026-11-27 的 IMU / LiDAR / TF 核验与方案 A 同样没有打开 Recording，也没有写新的步骤记录 CSV。
- **对称持续施力**：2026-11-30 的对称持续施力三次会话在同一目录写下了另外三份锁定 CSV，文件名、字节数与 SHA256 见验证页专节。

`$HOME/usv-projects/logs` **不是**上述 CSV 目录。

- 该路径在本机只见过适配器日志（如 `adapter.log`）。
- 隔离工程的记录目录与此不同，见 [已有验证结果 §记录器局部验证]({% link docs/operations/verification.md %}#记录器局部验证) 中的 `$RECORDS_DIR`。

{: .note }
实际部署时请将占位符替换为您的实际路径。不要把个人主目录的绝对路径写进页面正文。

{: .metadata }
**页面元数据**：文档整理日期 2026-11-30<br>
· **锁定版本表**：仍为 2026-11-24 交接记录。<br>
· **测试场景与 CSV 目录**：2026-11-25 本机实测补记。<br>
· **子模块提交**：已经 GNSS、IMU、2026-11-29 许可证与 2026-11-29 17:50:07 PST（合 2026-11-30 09:50:07 Asia/Shanghai（UTC+8）） 持续施力第 0 段只读复核。<br>
· **状态**：2026-11-30 已纳入站点，记录阶段 1 对称持续施力对照（窗口规则修订）。第 0 段 `WARNCOUNT=2` 只记录工作区脏标记，不是记录器已修好。
