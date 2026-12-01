# Mid-360 采集

[English](README.md) | [简体中文](README_zh.md)

## 节点接口与接线

将 Livox 的 ROS 2 驱动接入 Dora。激光惯性里程计可同时订阅点云和 IMU 两路数据。

| 运行入口 | 输入 | 输出 | 常见上游类型 | 常见下游类型 |
| --- | --- | --- | --- | --- |
| `livox_mid360` | `tick`, `finish` | `point_cloud`, `imu`, `status` | 传感器 / 定时器 | 状态估计 / 调用方 |

命令定义 · [pyproject.toml](pyproject.toml) (`livox_mid360`)

端口定义 · [interfaces.md](docs/interfaces.md) · [codec.py](src/forge_devices_livox_mid360/codec.py) · [node.py](src/forge_devices_livox_mid360/node.py)

示例接线

- [examples/dataflow.yaml](examples/dataflow.yaml) — `dora/timer/millis/20` → `livox_mid360/tick`

### Endpoint 注册与 Tool 映射

本仓节点通过 Dora 端口接入，未注册 Forge ToolEndpoint。

### 版本适用范围

| 分支 | 运行环境 | 对应版本源码 |
| --- | --- | --- |
| `main` | Forge 2.x | [pyproject.toml](pyproject.toml) · [接口实现](src/forge_devices_livox_mid360/node.py) |

## BREAKING CHANGE: Forge 2.x / Dora 1.x migration

升级时须配套部署 Forge 包、Dora CLI/coordinator/daemon 及所有上下游节点，并在匹配环境重新构建可执行制品；不支持在 Forge 1.x / Dora 0.4.x 数据流中仅替换单个节点。

锁定的 Python 基线为 `forge-msgs==2.1.0`、`forge-common==2.1.0`、`Pillow==13.0.0` 和 `dora-rs==1.0.1`。Forge 各包族独立版本化，`forge_msgs.v1` 消息命名空间保持不变。

`2.0.0` 将 Node 主版本号与 Forge 兼容线对齐。此前已发布的 `0.x` Forge 2 制品保持不可变；本次版本对齐不改变其运行算法或消息接口。此处的部署破坏性变更指从 Forge 1 / Dora 0.4 迁移，不指此前的 Forge 2 制品。回退须保留上一套匹配的制品和锁文件。本仓库目前未提供 `stable/1.x` 维护分支或 Forge 1 发布工作流。

源码检查、二进制构建和仿真验证是不同验收阶段。真机、长时间运行及回退验收须在目标部署环境完成，版本声明本身不代表这些验收通过。

接收 Livox 点云与 IMU，发布 Forge PointCloudBuffer 和 Imu，保留逐点时间、线号、反射率和采样上下文。

## Node、Endpoint 与 Tool API

| 项目 | 当前实现 |
| --- | --- |
| 生产 Node | 1：`livox_mid360`；源码入口 `forge_devices_livox_mid360.main:main`；制品入口 `livox_mid360/livox_mid360` |
| 辅助程序 | `--version`、`--check-config`、`--check-runtime` 是离线 CLI 模式，不另计 Node |
| Tool 支持 | 仅数据面，不实现 ToolEndpoint provider 或 caller |
| Endpoint / operation | 0 / 0；Dora policy 消息不属于 ToolEndpoint operation |
| 直接 HTTP Tool API | 0；外部策略与 Gateway 负责面向调用方的 Tool |
| Gateway Tools | 本仓库不固定 Tool ID；绑定由消费方 Skill 配置 |

消息输入输出、单位和生命周期见[接口契约](docs/interfaces.md)。源码：[入口](src/forge_devices_livox_mid360/main.py)、[处理器](src/forge_devices_livox_mid360/node.py)。部署示例：[dataflow](examples/dataflow.yaml)、[配置](config/)。运行与发布章节说明依赖锁、制品结构及源码溯源。

## 运行要求

- Node 版本：`2.0.0`；兼容 **Forge 2**。
- Linux x86_64、Ubuntu 24.04、Python 3.12 ABI、ROS 2 Jazzy。
- Dora CLI / Python 绑定 `1.0.1`、Forge Msgs / Common `2.1.0`（精确构建依赖见 uv.lock）。
- ROS 2、算法后端、Livox 消息工作空间由部署方提供，不包含在 Node 包内。启动前加载对应 ROS setup，运行 `--check-runtime` 检查环境；该命令不连接硬件。

制品是 `directory_tar_gz`，解压后保留整个 `livox_mid360/` 目录，入口为 `livox_mid360/livox_mid360`。冻结包包含 Dora Python 绑定，须与 Dora 1.x 及 Forge 2 对等节点一起使用；旧 Forge 1 制品保持原版本，不原地替换。

## 能力边界与可选配置

- 默认订阅外部 Livox 驱动；配置 `managed_driver` 后可托管独立驱动进程。网络地址、配置文件、时钟映射和输出话题由调用方提供。
- 托管模式只修改会话目录中的网络配置副本，不修改原始配置。仅停止自己启动的进程。
- 托管模式依赖驱动的 `FORGE_SENSOR_CLOCK` 诊断；不带此诊断的普通驱动应使用外部管理模式，并按接口提供已核对的时钟信息。不会猜测传感器时钟或宣称具有 PTP 精度。

这些能力通过配置启用，未配置的可选功能保持关闭。Node 仅拥有自己的后端子进程，不接管其他应用进程或写入机器人厂家工程。快照是运行观测，不是控制接口；读取方负责检查时效。

## 开发与构建

```bash
uv sync --frozen --group dev --group build
uv run livox_mid360 --check-config --config config/sensor.example.yaml
uv run --frozen pytest
uv run --frozen ruff check .
source /opt/ros/jazzy/setup.bash
# 按部署环境加载所需消息及算法工作空间。
BUILD_PYTHON=.venv/bin/python bash scripts/build_pyinstaller.sh
```

配置示例中的路径和话题需由使用者填入；实际执行应由 Dora dataflow 编排。构建时使用与测试相同的依赖环境。`--version`、配置检查和单元测试不替代 ROS 后端及真机验收。

接口说明见 [docs/interfaces.md](docs/interfaces.md)，配置在 `config/`，实现位于 `src/`，测试位于 `tests/`。构建工具、测试及源码不随冻结运行制品提供。

## 版本化发布

在个人 fork 修改并通过 PR 合入 main。创建与 pyproject.toml 一致的新 annotated `v2.X.Y` tag，推送后手动运行 `Build versioned release`，指定 `release_line=2.x` 和该 tag。该工作流仅接受稳定的 `v2.X.Y` tag，拒绝其他主版本及预发布 tag。工作流检查源码、Forge 2/Dora 版本、依赖锁、测试和 lint，在 Ubuntu 24.04 / ROS 2 Jazzy 构建并检查真实冻结入口，再生成带 SHA256 与源码元数据的 Draft Release。发布者核查后发布，再单独登记资源平台。

制品格式为 `<entrypoint>-v<version>-ubuntu24.04-x86_64-ros2-jazzy.tar.gz`。已存在 Release 或资产不覆盖，改变字节必须使用新版本。外部 ROS 与算法后端不随包提供；构建期 Livox 仅编译经过摘要核对的官方消息定义，不运行驱动。CI 与仿真验证不代表真机验收。
