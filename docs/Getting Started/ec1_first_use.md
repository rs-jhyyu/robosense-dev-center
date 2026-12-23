---
title: EC1 First Use Guide
sidebar_position: 4
---

# EC1 First Use Guide

This guide helps you connect an EC1, start RSView Pro, and verify point cloud data on Windows or Linux. It also covers building and running the EC1 SDK on Linux.

## 1. Prepare the hardware and software

### Windows

Before starting RSView Pro for the first time, install the USB driver from the RSView Pro package:

```text
rs_usb_driver\windows\RS_USB_driver_install.bat
```

Run the script as Administrator and follow the prompts.

Prepare the EC1, coaxial communication cable, interface adapter box, AC power cable and adapter, and Type-C-to-USB cable. The computer must provide a USB 3.0 or newer port.

<figure className="doc-figure">
  <img src={require('./images/ec1/ec1-device.png').default} alt="EC1 device" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">EC1 hardware</figcaption>
</figure>

<figure className="doc-figure">
  <img src={require('./images/ec1/power-box.png').default} alt="EC1 interface adapter box" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">Interface adapter box</figcaption>
</figure>

### Linux

Ensure that RSView Pro, the EC1 SDK package, and a supported ROS 1 or ROS 2 environment are installed. The commands below use ROS 1 unless the ROS 2 alternative is explicitly shown.

## 2. Connect the EC1

Connect the EC1, coaxial cable, interface adapter box, power adapter, and Type-C-to-USB cable according to the hardware wiring diagram.

<figure className="doc-figure">
  <img src={require('./images/ec1/wiring-diagram.jpg').default} alt="EC1 hardware wiring diagram" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">EC1 wiring diagram</figcaption>
</figure>

After powering on the device, check the GMSL indicator beside the EC1 interface:

- A flashing green light indicates that power or connection status is normal.
- If the indicator is off, check the power supply, cable, and connector before starting the software.

## 3. Start RSView Pro

### Windows

From the RSView Pro installation directory, run:

```text
bin\RSViewPro.exe
```

Select **Add → Online Lidar Configuration**, wait for the device search to complete, and confirm that the `Online-Lidar` indicator is active.

### Linux

From the RSView Pro working directory, run:

```bash
./run.sh
```

If the Qt platform plugin cannot start because `xcb-cursor0` is missing, install the dependency and restart RSView Pro:

```bash
sudo apt update
sudo apt install libxcb-cursor0
./run.sh
```

On the first run, `run.sh` may configure USB permissions by adding a udev rule. This may require `sudo`; after the rule is installed, unplug and reconnect the EC1 before connecting it again. If permission configuration fails, try `sudo ./run.sh`.

<figure className="doc-figure">
  <img src={require('./images/ec1/rsview-linux.png').default} alt="RSView Pro on Linux" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">RSView Pro running on Linux</figcaption>
</figure>

## 4. Build and run the EC1 SDK on Linux

The SDK supports ROS 1 and ROS 2. Make sure the commands match the ROS version installed on the computer.

### 4.1 Unpack the SDK

Create a working directory and unpack the outer package:

```bash
mkdir -p ~/EC1
cd ~/EC1
tar -zxvf rsec1_sdk_v1.0.3.1.tar.gz
```

Confirm that the extracted directory contains `rslidar_sdk.tar.gz`, then unpack it:

```bash
tar -zxvf rslidar_sdk.tar.gz
```

The SDK package may contain an empty `src/rs_driver` directory. Before compiling, unpack the matching `rs_driver` package and copy it into the SDK:

```bash
unzip rs_driver-v1.0.0-internal*.zip
cp -a rs_driver-v1.0.0-internal/. rslidar_sdk/src/rs_driver/
```

If you switch between source and prebuilt `rs_driver`, remove the CMake cache before rebuilding so the previous detection result is not reused.

<figure className="doc-figure">
  <img src={require('./images/ec1/sdk-extract.png').default} alt="EC1 SDK extraction result" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">Extracted EC1 SDK files</figcaption>
</figure>

### 4.2 ROS 1

Place the SDK in a ROS 1 workspace and compile it:

```bash
mkdir -p ~/EC1/EC1_ws/src
cp -a ~/EC1/rslidar_sdk ~/EC1/EC1_ws/src/
cd ~/EC1/EC1_ws
catkin_make
source devel/setup.bash
roslaunch rslidar_sdk start.launch
```

### 4.3 ROS 2

For a ROS 2 workspace, use:

```bash
cd ~/EC1/EC1_ws
colcon build --symlink-install
source install/setup.bash
```

### 4.4 Resolve the `ptp_master` startup error

If the launch output reports that `ptp_master` has died, open the EC1 launch file and change the corresponding PTP master parameter from `true` to `false`, then restart the SDK. Confirm the correct point cloud topic in RViz.

<figure className="doc-figure">
  <img src={require('./images/ec1/ptp-master-error.png').default} alt="ptp master startup error" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">Example `ptp_master` error</figcaption>
</figure>

<figure className="doc-figure">
  <img src={require('./images/ec1/start-launch.png').default} alt="start launch configuration" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">Disable the PTP master parameter when required</figcaption>
</figure>

<figure className="doc-figure">
  <img src={require('./images/ec1/rviz-pointcloud.png').default} alt="EC1 point cloud in RViz" className="doc-figure-img" />
  <figcaption className="doc-figure-caption">EC1 point cloud in RViz</figcaption>
</figure>

## 5. Common troubleshooting

| Symptom | Likely cause | Action |
| --- | --- | --- |
| GMSL indicator is off | Power or cable connection problem | Check the power supply, connectors, and harness |
| Windows cannot connect to EC1 | USB driver missing or port is below USB 3.0 | Install the driver and use a USB 3.0 or newer port |
| RSView Pro cannot start on Linux | Missing Qt runtime dependency | Install `libxcb-cursor0` and restart `run.sh` |
| `catkin_make` fails | ROS environment, workspace, or dependency problem | Check the ROS version, workspace layout, and build output |
| `roslaunch` fails | Missing launch file or incorrect package configuration | Check `start.launch`, package compilation, and the terminal output |
| RViz has no point cloud | Wrong topic, frame, or display setting | Check the topic frequency, frame, and selected topic in RViz |
| RViz reports `Unsupported image encoding [yuv422]` | The image decoder lacks `libyuv` support | Enable image undistortion in the SDK configuration or install the required image dependency |
