---
title: EC1 首次使用操作指南
sidebar_position: 4
---

## 操作目标

本教程用于指导首次使用 EC1 的用户完成设备连接、软件启动及数据验证。完成本教程后，你可以：

1. 正确连接 EC1 及配套线束，确认设备连接状态正常。
2. 在 Windows 或 Linux 系统下启动 RSView Pro，完成设备连接与预览。
3. 在 Linux 系统下编译并运行 EC1 SDK。
4. 在终端中检查雷达数据是否正常输出，并通过可视化工具查看点云效果。

## 准备工作

### 软件准备（Windows）

首次使用 RSView Pro 前，需要先安装 USB 驱动。驱动脚本位于 RSView Pro 软件安装包中的以下路径：

```text
rs_usb_driver\windows\RS_USB_driver_install.bat
```

1. 打开 RSView Pro 软件安装包所在目录。
2. 找到上述驱动安装脚本。
3. 右键单击 `RS_USB_driver_install.bat`，选择“以管理员身份运行”。
4. 按照系统提示完成驱动安装。

### 硬件准备

| EC1 和同轴通信线 | 接口适配盒 | AC 电源线和电源适配器 | Type-C 转 USB 连接线 |
| --- | --- | --- | --- |
| <img src={require('@site/docs/Getting Started/images/ec1/ec1-device.png').default} alt="EC1 设备" /> | <img src={require('@site/docs/Getting Started/images/ec1/power-box.png').default} alt="接口适配盒" /> | <img src={require('@site/docs/Getting Started/images/ec1/power-adapter.png').default} alt="AC 电源线和电源适配器" /> | <img src={require('@site/docs/Getting Started/images/ec1/usb-cable.png').default} alt="Type-C 转 USB 连接线" /> |

### 电脑接口要求

请确保电脑具有 **USB 3.0 或更高规格的接口**。如果没有可用的 USB 3.0 接口，可使用支持 USB 3.0 数据传输的 USB-C 多功能转换器或扩展坞。

## 硬件连接

### 线束连接

按照线束连接示意图，将 EC1、同轴通信线、接口适配盒、电源适配器及 Type-C 转 USB 连接线正确连接。

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/wiring-diagram.jpg').default} alt="EC1 及配套线束连接示意图" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">EC1 及配套线束连接示意图</figcaption>
</figure>

### 检查设备状态

完成连接后，查看 EC1 侧边 GMSL 接口处的指示灯。

- **绿灯闪烁：** 供电或连接状态指示正常，可以继续进行软件连接。
- **指示灯未亮：** 请检查电源、线束及接口连接情况，确认无误后再启动软件。

## 启动 RSView Pro

### Windows 系统

1. 进入 RSView Pro 软件目录，运行 `bin\RSViewPro.exe`。
2. 在软件界面中选择 **Add → Online Lidar Configuration**。
3. 等待软件搜索并连接在线设备，查看左侧 `Online-Lidar` 指示灯。

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/rsview-linux.png').default} alt="RSView Pro 中的在线雷达状态" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">RSView Pro 在线雷达状态</figcaption>
</figure>

### Linux 系统

打开终端，进入 RSView Pro 的工作目录，执行启动脚本：

```bash
./run.sh
```

如果启动时提示缺少 `xcb-cursor0` 或 `libxcb-cursor0`，无法加载 Qt 的 `xcb` 平台插件，可执行以下命令安装依赖，然后重新启动：

```bash
sudo apt update
sudo apt install libxcb-cursor0
./run.sh
```

首次运行时，`run.sh` 会检测 USB 设备权限，并在需要时写入 udev 规则（RoboSense USB Vendor ID 为 `3840`）。这一步可能需要 `sudo` 授权，仅需配置一次。配置完成后，请**重新插拔设备**再进行连接。若权限配置失败，可尝试运行 `sudo ./run.sh`。

软件启动后，按界面提示连接在线设备，检查设备状态和预览效果。

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/rsview-pointcloud.png').default} alt="EC1 连接后在 RSView Pro 中显示的点云" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">RSView Pro 点云预览</figcaption>
</figure>

## Linux 下编译并运行 EC1 SDK

> **环境说明：** EC1 SDK 支持 ROS 1 和 ROS 2。`catkin_make`、`source devel/setup.bash` 和 `roslaunch` 是 ROS 1 命令；仅安装 ROS 2 时，请使用下文的 ROS 2 构建命令。

### 创建工作目录并解压 SDK

创建 `~/EC1` 工作目录，将 SDK 外层压缩包 `rsec1_sdk_v1.0.3.1.tar.gz` 复制到该目录，然后解压：

```bash
mkdir -p ~/EC1
cd ~/EC1
tar -zxvf rsec1_sdk_v1.0.3.1.tar.gz
```

检查解压结果，确认包含 `rslidar_sdk.tar.gz`。

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/sdk-extract.png').default} alt="EC1 SDK 外层压缩包解压结果" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">EC1 SDK 解压结果</figcaption>
</figure>

在包含 `rslidar_sdk.tar.gz` 的目录下解压雷达 SDK：

```bash
tar -zxvf rslidar_sdk.tar.gz
```

如果 SDK 包中的 `rslidar_sdk/src/rs_driver` 目录为空，请先解压配套的 `rs_driver`，将其内容复制到该目录，否则编译会失败。`rs_driver` 支持源码和预编译库两种形式，CMake 会通过 `RS_DRIVER_PREBUILT` 标记文件自动识别。切换形式后，请清除 CMake 缓存再编译。

### 配置 ROS 工作空间

将 SDK 工程放在工作空间的 `src` 目录下。ROS 1 工作空间结构示例如下：

```text
EC1/
└── EC1_ws/
    └── src/
        └── rslidar_sdk/
            ├── CMakeLists.txt
            ├── package.xml
            ├── launch/
            └── ...
```

如果 SDK 解压到 `~/EC1/rslidar_sdk`，可执行：

```bash
mkdir -p ~/EC1/EC1_ws/src
cp -a ~/EC1/rslidar_sdk ~/EC1/EC1_ws/src/
```

### 编译并启动 EC1 SDK

**ROS 1**：在工作空间根目录下编译并启动：

```bash
cd ~/EC1/EC1_ws
catkin_make
source devel/setup.bash
roslaunch rslidar_sdk start.launch
```

**ROS 2**：使用 `colcon` 构建。加上 `--symlink-install` 后，修改源码目录下的 `config.yaml` 或启动文件时无需重新编译即可生效。

```bash
cd ~/EC1/EC1_ws
colcon build --symlink-install
source install/setup.bash
```

### 处理 `ptp_master` 启动报错

如果启动时提示 `REQUIRED process [ptp_master-2] has died!`，打开 SDK 的 `start.launch`，将用于启动 PTP master 的参数从 `true` 改为 `false` 并保存。

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/start-launch.png').default} alt="start.launch 中需要修改的 PTP master 参数" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">在 start.launch 中关闭 PTP master</figcaption>
</figure>

重新启动 SDK，检查终端中的雷达数据输出，并在 RViz 中选择正确的点云话题。

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/rviz-pointcloud.png').default} alt="RViz 中显示的 EC1 点云" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">RViz 点云预览</figcaption>
</figure>

## 常见问题排查

| 现象 | 可能原因 | 建议处理方式 |
| --- | --- | --- |
| GMSL 接口指示灯未闪烁 | 供电或线束连接不正常 | 检查电源、接口及线束 |
| Windows 下无法连接设备 | 驱动未安装或 USB 接口规格不满足要求 | 检查驱动安装状态，换用 USB 3.0 或更高规格接口 |
| Linux 下 RSView Pro 无法启动 | Qt 运行依赖缺失 | 根据报错安装缺失的依赖库 |
| `catkin_make` 编译失败 | ROS 环境、工程目录或依赖配置异常 | 检查 ROS 版本、工作空间结构及编译日志 |
| `roslaunch` 无法启动 | 启动文件不存在、软件包未正确编译或配置异常 | 检查 `start.launch` 路径及终端报错 |
| RViz 中没有点云 | 话题未发布、Frame ID 不正确或未选择正确的话题 | 在 RViz 中检查话题频率、坐标系及显示设置 |
| RViz 添加 Image 话题后无图像，提示 `Unsupported image encoding [yuv422]` | 相机未去畸变时输出 YUV422，系统解码库缺少 `libyuv` 依赖 | 在 SDK 的 `config.yaml` 中将 `ros_enable_image_undistort` 从 `false` 改为 `true` 并保存 |

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/rviz-image-error.png').default} alt="RViz 提示不支持 YUV422 图像编码" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">RViz 图像编码报错</figcaption>
</figure>

<figure className="doc-figure">
  <img src={require('@site/docs/Getting Started/images/ec1/rviz-image-preview.png').default} alt="RViz 的 Image 话题正常显示图像" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">开启图像去畸变后的 RViz 预览</figcaption>
</figure>
