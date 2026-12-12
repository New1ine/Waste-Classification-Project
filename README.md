# 智能垃圾分类系统（Smart Waste Classification System）

本项目包含机械结构设计、电路设计、嵌入式固件开发及上位机软件，构建了一套完整的智能垃圾分类系统。

## 📂 目录结构

- **Software/**：上位机代码，基于 Python + YOLOv5-Lite，实现视觉识别与串口通信。
- **Firmware/**：下位机固件，基于 STM32F103 + FreeRTOS，实现上位机信息处理、步进电机与舵机控制，以及 OLED 日志显示。
- **Hardware/**：PCB 工程文件，采用立创EDA专业版设计。
- **Mechanical/**：3D 机械结构设计，包含 SolidWorks 源文件及用于 3D 打印的 STL 文件。

## 🚀 快速开始

### 1. 软件端（Software）

**开发环境：**
- Python 3.8+
- 安装项目依赖：

```bash
pip install -r Software/requirements.txt
```

**运行步骤：**

1. 连接 USB 摄像头及串口设备。
2. 进入软件目录：

```bash
cd Software
```

3. 启动主程序：

```bash
python gui.py
```

**注意：** 模型权重文件已包含在 `Software/weights/best2.pt`，无需额外下载。

### 2. 固件端（Firmware）

**开发环境：**
- Keil uVision 5（MDK-ARM）

**编译步骤：**

1. 使用 Keil uVision 5 打开以下工程文件：

```text
Firmware/MDK-ARM/Project.uvprojx
```

2. 点击 **Rebuild**，重新编译工程并生成 Hex 文件。

**烧录方式：**

- 使用 ST-Link Utility 进行烧录。
- 或通过 Keil uVision 5 直接下载至 STM32。

### 3. 硬件与机械结构（Hardware & Mechanical）

**PCB 设计：**

使用立创EDA专业版打开以下工程文件：

```text
Hardware/PCB.eprj2
```

**3D 机械结构：**

使用 SolidWorks 2020 或更高版本，打开 `Mechanical/` 文件夹内的 `.SLDASM` 装配体文件，即可查看和编辑完整的机械结构。
