# ReBot Arm Digital Twin & Control Stack — B601-RS

B601-RS（RobStride + SocketCAN）完整控制与仿真工程，包含 ROS 2 真机驱动、Three.js 网页、
RS 专用 MuJoCo 动力学场景、视觉检测、轨迹/IK 和 MCP 抓取 Agent。

本工程不把 DM 模型简单换皮为 RS。RS 使用独立机械模型、MIT 控制、125 Hz 在线平滑、
真机反馈动画和安全状态机。具体差异见：

- [完整中文使用手册](USER_MANUAL_ZH.md)
- [DM/RS 控制模式、频率、速度与优化对比](DM_RS_COMPARISON_ZH.md)
- [RS 数据流与处理链](DATA_FLOW_RS_ZH.md)
- [完整开发者手册](DEVELOPER_GUIDE_ZH.md)

## 功能

- RS 真机：SocketCAN `can0`、MIT 125 Hz、关节/TCP/夹爪网页控制；
- 在线运动平滑：60 Hz 网页目标 + 125 Hz 限速度/加速度/jerk 参考；
- 真机反馈显示：自适应低通、死区、插值，实线反馈与目标影子分离；
- 安全控制：非零位失能前回零、回零验证、旧目标清理、命令状态仲裁；
- 重力补偿：故障恢复、力矩限幅、夹爪默认低阻助力/退出自动保持；
- 真机示教：同步记录 J1–J6 与夹爪，30 Hz 重采样和平滑回放；
- 轨迹与 TCP：`FollowJointTrajectory`、动作速度保护、自适应 DLS IK；
- MuJoCo：RS 专用模型、动力学、薄桌面、彩色物体、相机和检测；
- Agent：颜色检测、抓取、IK/关节工具和可选自然语言入口。

## 支持环境

- 推荐 Ubuntu 24.04 + ROS 2 Jazzy；
- 支持 Ubuntu 22.04 + ROS 2 Humble（真机需自行回归）；
- Python 3.12/3.10，Node.js 18+；
- 真机 CAN：`can0`，1 Mbps。

## 安装

```bash
./setup.sh --check       # 只检查，不修改系统
./setup.sh --yes         # 一键安装依赖、资源并构建
./rebotarm doctor        # 安装完成后复查
```

控制 SDK 已作为普通源码保存在 `rebotarm_ros2_RS/third_party/`；运行所需的 MuJoCo 模型
XML 与 STL 网格已合入 `rebotarm_ros2_RS/src/rebotarm_mujoco_rs/models/`。它们都不是
submodule 或嵌套 Git 仓库，一次普通 clone 即可取得完整构建输入。来源基线为：

- `Yang-Ci/reBotArm_control_py`：`5ba28acef46237eb6a7560658bbc43b06cf8a259`
- `LAN-GER/reBot-B601-RS-for-mujoco_sim`：`1249cb6efdf393ba636056fc41df30dc6ba389aa`

这里只使用 MuJoCo 上游工程的模型资源，不依赖其 `rebot_b601_rs_sim` 算法、示例或测试。
安装脚本只检查本地 SDK 和模型是否存在，然后创建独立 Python venv、执行 rosdep 和
`colcon build --symlink-install`。它不会联网拉取或重置 SDK/模型；已有 `.env`
也不会被覆盖。

## 快速启动仿真

终端 1：

```bash
./rebotarm start rs_sim
```

默认会打开 MuJoCo 窗口并启用 `physics` 动力学，同时启动 Fake Driver、场景相机、颜色
检测、MCP Agent 和 rosbridge。

终端 2：

```bash
./rebotarm start web
```

### 在网页连接并验证联动

1. 两个终端保持运行。在运行仿真的电脑上打开 `http://localhost:3002`，进入「ROS2 桥接」面板，控制目标选「RS 仿真（/rebotarm_rs）」。
2. 在 WebSocket 输入框实际填入 `ws://127.0.0.1:9090`，点「连接 ROS」。灰色地址只是占位提示。从另一台电脑访问时，网页用 `http://<仿真电脑的IP>:3002`，WebSocket 用 `ws://<仿真电脑的IP>:9090`。`web_mujoco` 的 `5173` 页面在浏览器内独立运行物理仿真，没有 ROS 连接。
3. 等待页面显示「RS 仿真：已自动允许网页控制」，勾选「镜像 RS MuJoCo 实际状态到网页」。小幅拖动 J1 滑块，确认桌面 MuJoCo 窗口里的机械臂转动，网页模型跟随仿真反馈。默认 `physics` 模式下，仿真按动力学追踪关节目标，网页接收的是实际关节角，因此两边的画面可能有短暂延迟。

联动成功后，可以用滑块控制六个关节和夹爪，尝试末端位姿控制，或通过俯视相机观察彩色物块和抓取过程。这一路使用 `/rebotarm_rs` 的 Fake Driver。

### 网页滑块到 MuJoCo 的数据流

```mermaid
sequenceDiagram
    participant Web as 网页控制台
    participant Bridge as rosbridge
    participant Driver as Fake Driver
    participant Sim as 桌面 MuJoCo
    Web->>Bridge: WebSocket 发送 J1 目标角度
    Bridge->>Driver: 发布 ROS 关节指令
    Driver->>Sim: 发布逐步变化的参考角度
    Sim->>Sim: 计算运动并更新桌面模型
    Sim-->>Bridge: 发布实际关节角度
    Bridge-->>Web: WebSocket 回传关节状态
    Web->>Web: 镜像开启时用反馈更新网页模型
```

1. **网页发送目标角度。** 例如把 J1 从 `0°` 拖到 `10°`，网页将角度转换为弧度（约 `0.175 rad`），平滑发送拖动过程中的目标，并在松手后发送最终值。rosbridge 将这些 WebSocket 消息发布到 ROS 话题 `/rebotarm_rs/joints/joint1/cmd/mit`。
2. **MuJoCo 跟踪参考角度。** Fake Driver 按速度限制逐步更新关节位置，并通过 `/rebotarm_rs/joint_states` 提供给 MuJoCo。默认 `physics` 模式下，MuJoCo 用动力学计算机械臂如何跟踪这些角度，桌面窗口显示计算得出的姿态。
3. **网页接收实际角度。** MuJoCo 将当前角度发布到 `/rebotarm_rs/mujoco/joint_states`，rosbridge 再通过 WebSocket 转发给网页。物理仿真需要时间追上目标，因此滑块给出的 `10°` 和 MuJoCo 此刻的角度可能暂时不同。

「镜像目标关节状态到网页」控制最后一步的显示。在 RS 仿真模式下，该开关显示为「镜像 RS MuJoCo 实际状态到网页」。勾选后，网页模型会跟随回传的实际角度。拖动时，网页会短暂保留你刚设置的姿态，避免较早的反馈把滑块拉回去。取消勾选后，只要 ROS 已连接且仿真驱动已就绪，滑块仍会发送指令，网页模型与桌面模型可能显示不同的姿态。

``` text
rosbridge 是ROS（机器人操作系统）生态中的一个通信桥接组件，它的核心作用是让非 ROS 程序（如网页浏览器、手机 App、Python 脚本）能够与 ROS 系统进行交互。
它的典型应用场景是开发机器人的 Web 监控界面或远程控制台。

- 配套客户端：官方及社区提供了多种语言的客户端库，方便你直接调用，例如 roslibjs (JavaScript)、roslibpy (Python)、jrosbridge (Java) 等。

- 常用包：通常你安装的是 rosbridge_suite，它包含核心库 rosbridge_library、WebSocket 服务端 rosbridge_server 以及提供 ROS 信息查询服务的 rosapi。
它主要通过 JSON + WebSocket 来实现：

协议层 (Rosbridge Protocol)：定义了一套基于 JSON 的指令格式。任何能发送 JSON 的语言，都可以通过这套指令来发布/订阅话题、调用服务等。

传输层 (通常用 WebSocket)：rosbridge_server 包提供了一个 WebSocket 服务端。因为 WebSocket 是低延迟的双向通信，特别适合网页浏览器与机器人之间的实时数据交换。
```

### 仿真连接排查与启动选项

页面仍显示「离线」时，检查地址和 `9090` 端口。若显示桥接已连接但目标未就绪，在仿真电脑的第三个终端检查以下话题是否有数据：

```bash
source scripts/rs_env.sh
ros2 topic echo /rebotarm_rs/arm_status --once
ros2 topic echo /rebotarm_rs/mujoco/joint_states --once
```

无窗口/运动学运行：

```bash
REBOTARM_MUJOCO_VIEWER=false ./rebotarm start rs_sim
REBOTARM_MUJOCO_MODE=kinematic ./rebotarm start rs_sim
```

仿真场景主要话题：

```text
/rebotarm_rs/mujoco/joint_states
/rebotarm_rs/mujoco/object_states
/rebotarm_rs/mujoco/overhead_rgb/image_raw
/rebotarm_rs/vision/color_blocks/detections
```

MCP 地址：`http://127.0.0.1:8081/mcp`。

## 快速启动真机

先配置 CAN（脚本会自动检查接口、设置 1 Mbps 并打印链路状态）：

```bash
./scripts/start_rs_can.sh   # 启动 can0
./scripts/stop_rs_can.sh    # 关闭 can0
```

接口名或波特率不同时可用参数/环境变量覆盖：
`./scripts/start_rs_can.sh can1` 或 `RS_CAN_IFACE=can1 RS_CAN_BITRATE=500000 ./scripts/start_rs_can.sh`。
等价的手动命令：

```bash
sudo ip link set can0 down 2>/dev/null || true
sudo ip link set can0 type can bitrate 1000000
sudo ip link set can0 up
ip -details link show can0
```

确认工作区无人、急停可用后启动：

```bash
REBOTARM_RS_HARDWARE_CONFIRM=I_UNDERSTAND_RS_WILL_MOVE \
  ./rebotarm start rs
```

另开终端执行 `./rebotarm start web`，打开网页并选择 `/rebotarm`。首次测试建议把关节速度
降到 0.2–0.4 rad/s，一次只动一个关节。

真机驱动使用 `Ctrl+C` 停止，不要用 `Ctrl+Z`。如果上次控制器被暂停或异常残留，再次
运行启动命令会先请求旧控制器安全退出，再清理僵尸 Fast DDS 资源并启动新实例。

## 三层频率

| 层 | 默认频率 | 职责 |
| --- | ---: | --- |
| 网页目标 | 最高 60 Hz | 关节滑块和 TCP IK 连续更新目标 |
| Leader 臂 UART 采样 | 目标 60 Hz | 同步读取 7 个舵机，每个新样本立即更新跟随目标；实际频率取决于串口读取耗时 |
| 真机同步反馈查询 | 20 Hz | 刷新电机测量缓存，不阻塞实时发送环 |
| ROS 真机状态 | 60 Hz | 从缓存发布反馈、控制目标和参考 |
| RS 电机 MIT 控制 | 125 Hz | 网页流生成限 jerk 参考，Leader 按最新目标限速；用缓存计算重力前馈并发送到电机 |

Leader 遥操作在 MIT 发送环按最新采样目标限速跟随，不叠加网页目标的二阶平滑，避免主臂
停下后参考仍缓慢收敛。关节参考仍受页面设置的速度上限约束，但不经过网页流的加速度和
jerk 滤波；主臂动作超过速度上限时，从臂仍会落后。关节限位、反馈超时和会话看门狗继续生效。
Leader 的六关节 MIT 发送采用官方 RS follower 的 `v_des=0`，避免把 60 Hz 采样的阶梯
位置差分成 125 Hz 速度脉冲。重力前馈仍从缓存计算；跟随期间采用官方开启重力前馈时的
增益：Kp `[50, 50, 50, 30, 50, 50]`，Kd `[3, 5, 5, 3, 4, 4]`，由配置中的
`control.leader_mit_kp` / `control.leader_mit_kd` 管理。暂停或停止后恢复普通保持增益。

RS Leader 夹爪参考速度为 `min(6 × 页面速度, control.leader_gripper_velocity_limit)`，
当前配置上限为 3 rad/s，减少快速开合时的限速追赶；适配器仍硬限制在普通夹爪最大值
5 rad/s 内。旧配置未指定该项时保留 1.5 rad/s。普通夹爪控制及其增益不受此项影响。

网页显示通常按屏幕 60 Hz 绘制，但真机状态经 rosbridge 默认最多 12.5 Hz 到达，浏览器在
测量值间插值。画面刷新率不是控制器频率。

## 关键默认值

```text
网页 vlim             1.2 rad/s（范围 0.05–1.5）
普通真机轨迹速度保护  0.60 rad/s（仅局部超速段延时）
TCP 示教回放保护      1.20 rad/s（匹配实时拖拽）
在线加速度限制        4 rad/s²
在线 jerk 限制        30 rad/s³
J1–J6 滑块阻尼        30 ms
J7 夹爪拖动           独立宽度通道，每绘制帧只发送最新目标
MuJoCo 同步           250 Hz
Fake Driver 状态      100 Hz
```

项目启动脚本默认把 ROS 2 发现范围设为 `LOCALHOST`，避免 Wi-Fi 漫游或 IP 地址变化后，
先后启动的 rosbridge 与控制器落入不同 DDS 网络。网页端口仍监听局域网地址，不影响其他
设备打开网页。只有确实需要另一台计算机直接加入 ROS 图时，才在两个终端都设置
`REBOTARM_ROS_DISCOVERY_RANGE=SUBNET` 后启动。

完整状态表和算法说明见 [DM_RS_COMPARISON_ZH.md](DM_RS_COMPARISON_ZH.md)。

## 抓取 Agent

仿真中默认有红色方块、蓝色长方块和黄色圆柱。`pick_color` 执行俯视抓取，并在物体实际
升高后才报告成功。不配置大模型时，MCP 工具仍可直接使用。

启用自然语言 Agent：

```bash
export DASHSCOPE_API_KEY='你的 Key'
export REBOTARM_LLM_MODEL='qwen-plus'
./scripts/start_rs_text_agent.sh
```

Dashboard 默认地址为 `http://localhost:8082`。

## 常用命令

```bash
./rebotarm doctor
./rebotarm start rs_sim [--force]
./rebotarm start web
REBOTARM_RS_HARDWARE_CONFIRM=I_UNDERSTAND_RS_WILL_MOVE ./rebotarm start rs
./rebotarm status
./rebotarm stop
./scripts/read_rs_motor_temps.py   # 停止真机控制器后读取各关节电机温度
```

日常使用统一通过 `rebotarm` 入口。`scripts/setup_rs_workspace_init.sh` 是一键安装脚本内部使用的
ROS 工作区构建器；`scripts/start_rs_dual.sh` 仅用于同时启动真机 `/rebotarm` 和 Fake Driver
`/rebotarm_rs` 做接口对照，不包含完整 MuJoCo 场景。

## 开发验证

```bash
source scripts/rs_env.sh
python3 -m pytest rebotarm_ros2_RS/src/rebotarmcontroller/test -q

cd rebotarm_ros2_RS
colcon build --symlink-install
colcon test --packages-select rebotarmcontroller
colcon test-result --verbose
```

Shell 与网页语法检查：

```bash
bash -n setup.sh rebotarm scripts/*.sh
node --check reBotArm_simulator-RS/server.js
node --check reBotArm_simulator-RS/public/js/ros/rebot-ros-ui.js
node --check reBotArm_simulator-RS/public/js/rebot-sim.js
```

## 本地源码维护

`rebotarm_ros2_RS/third_party/` 中的 SDK 和 MuJoCo 源码由本仓库直接跟踪。不要在其中运行
`git init`，也不要再 clone 形成嵌套仓库。更新上游时直接审查普通文件差异并提交到本
仓库，确保其他用户只需 clone 一次即可得到完整工程。来源基线见
[`rebotarm_ros2_RS/third_party/README.md`](rebotarm_ros2_RS/third_party/README.md)。

## 安全与提交约定

- 不提交 `.env`、密钥、ROS bag、`build/`、`install/`、`log/`；
- 真机参数更改必须先仿真、再低速单关节、最后完整回归；
- 普通问题优先查 [数据流文档](DATA_FLOW_RS_ZH.md)

## RS 重力补偿模型

网页启动重力补偿时的实际链路为：

`/gravity_compensation/start` → ROS `HardwareManager` → SDK `RebotArm` →
`compute_generalized_gravity()` → RS URDF → `motorbridge` → `can0`

ROS 不直接调用 SDK 的
[`GravityCompensation.start()`](rebotarm_ros2_RS/third_party/reBotArm_control_py/reBotArm_control_py/controllers/gravity_compensation.py)，
因为该控制器会自行管理连接、使能状态，并在 125 Hz 循环中主动请求 CAN 反馈，可能与
ROS 已建立的连接和异步反馈循环冲突。ROS 适配层还提供：

- 启动增益平滑过渡；
- 20 Hz 异步硬件反馈缓存；
- `tau_scale` 和关节方向配置；
- 可选逐关节力矩限幅和控制循环异常后的自动保持恢复；
- J7 夹爪默认低阻随动助力及退出时自动保持；
- 状态机、重复启动保护；
- 停止后位置保持。

当前 SDK URDF 相比旧模型的质量调整如下：

| Link | 旧质量 | 新质量 | 变化 |
| --- | ---: | ---: | ---: |
| link2 | 1.972 kg | 1.552 kg | −0.420 kg |
| link3 | 1.062 kg | 1.252 kg | +0.190 kg |
| link4 | 0.660 kg | 0.460 kg | −0.200 kg |
| link5 | 0.1501 kg | 0.2012 kg | +0.0511 kg |
| link6 | 0.030 kg | 0.100 kg | +0.070 kg |

Pinocchio 模型总质量从约 6.3174 kg 降为 6.0085 kg。零位重力矩变化如下：

| 关节 | 旧版 | 新版 | 变化 |
| --- | ---: | ---: | ---: |
| J2 | +1.833 N·m | +1.545 N·m | −15.7% |
| J3 | +6.704 N·m | +6.764 N·m | +0.9% |
| J4 | +1.957 N·m | +2.001 N·m | +2.2% |

在 J2≈33.6° 姿态，J2 原始重力矩从约 +0.293 N·m 降为 +0.069 N·m；乘以当前
`tau_scale[J2]=0.92` 后，约从 +0.270 N·m 降为 +0.063 N·m。

以下动力学内容没有改变：

- link 的质心 inertial/origin；
- 惯量矩阵 ixx/iyy/izz/ixy/ixz/iyz；
- J1–J6 的关节原点；
- J1–J6 的旋转轴方向；
- J1–J6 的关节限位；
- 连杆拓扑结构。

静态重力补偿主要取决于质量和质心，因此质量调整会直接改变 `g(q)`。
