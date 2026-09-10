# EIE330 FPGA-BASED SYSTEM DESIGN — 学生文档 / Student Documentation

> 本仓库存放 **EIE330 FPGA-BASED SYSTEM DESIGN** 课程的学生参考文档，涵盖环境安装指南与 Linux 基础命令知识。
>
> This repository hosts student reference documents for the **EIE330 FPGA-BASED SYSTEM DESIGN** course, covering environment setup guides and essential Linux command-line knowledge.

---

## 📄 文档列表 / Documents

| 文档 / Document | 目标读者 / Target Audience | 内容说明 / Description |
|----------------|--------------------------|----------------------|
| [`Setup-Guide-Windows.md`](Setup-Guide-Windows.md) | Windows 用户 / Windows users | 在 VirtualBox 上安装 Ubuntu 22.04 AMD64 Desktop，并配置课程所需的全部软件环境。/ Install Ubuntu 22.04 AMD64 Desktop on VirtualBox and configure all required course software. |
| [`Setup-Guide-Windows-WSL.md`](Setup-Guide-Windows-WSL.md) | Windows 用户 / Windows users | 通过 WSL2 安装 Ubuntu 22.04（无需 VirtualBox），并配置课程所需的全部软件环境。/ Install Ubuntu 22.04 via WSL2 (no VirtualBox needed) and configure all required course software. |
| [`Setup-Guide-Mac-MChip.md`](Setup-Guide-Mac-MChip.md) | Mac (M1/M2/M3/M4) 用户 / Mac (Apple Silicon) users | 在 VirtualBox 上安装 Ubuntu 24.04 ARM64 Server，配置图形界面，并安装课程所需的全部软件环境。/ Install Ubuntu 24.04 ARM64 Server on VirtualBox, set up a graphical desktop, and configure all required course software. |
| [`Linux-Basics.md`](Linux-Basics.md) | 全体学生 / All students | 课程所需的最低 Linux 命令行知识，包括终端使用、常用命令、文件权限与路径操作。/ Minimum Linux command-line knowledge required for the course, including terminal usage, essential commands, file permissions, and path operations. |

---

## 🚀 快速开始 / Quick Start

请根据你的电脑系统选择对应的安装指南：

Please select the setup guide corresponding to your computer system:

- **Windows (VirtualBox 虚拟机 / VirtualBox VM)** → [`Setup-Guide-Windows.md`](Setup-Guide-Windows.md)
- **Windows (WSL)** → [`Setup-Guide-Windows-WSL.md`](Setup-Guide-Windows-WSL.md)
- **Mac (Apple Silicon / M 芯片)** → [`Setup-Guide-Mac-MChip.md`](Setup-Guide-Mac-MChip.md)

如果你是第一次使用 Linux，建议在安装完成后阅读 [`Linux-Basics.md`](Linux-Basics.md) 以熟悉基本的命令行操作。

If you are new to Linux, it is recommended to read [`Linux-Basics.md`](Linux-Basics.md) after installation to familiarize yourself with basic command-line operations.

---

## 📦 环境安装概览 / Setup Overview

按照指南完成安装后，你将拥有以下课程工具：

After following the guides, you will have the following course tools installed:

| 工具 / Tool | 用途 / Purpose |
|------------|-------------|
| **Ubuntu** (虚拟机 / VM) | 课程开发环境 / Course development environment |
| **VS Code** | 代码编辑器（支持 Verilog 语法高亮）/ Code editor (with Verilog syntax highlighting) |
| **GitHub Desktop** | Git 图形化管理工具 / Git GUI client |
| **Icarus Verilog** | Verilog 仿真器 / Verilog simulator |
| **GTKWave** | 波形查看器 / Waveform viewer |
| **Verilator** | 高速 Verilog 仿真器 / Fast Verilog simulator |
| **Verilog Quiz System** | 课程作业/考试系统 / Course assignment/exam system |
| **VGA Simulator** | FPGA 开发板 VGA 显示模拟器 / FPGA VGA display simulator |

---

## ❓ 常见问题 / FAQ

各安装指南的末尾均附有**故障排除**章节，涵盖安装过程中可能遇到的常见问题及解决方案。如果在安装过程中遇到问题，请先查阅对应文档的 Troubleshooting 部分。

Each setup guide includes a **Troubleshooting** section at the end, covering common issues and solutions you may encounter during installation. If you run into problems, please check the Troubleshooting section of the corresponding document first.

---

*祝你安装顺利，学习愉快！如有问题，请及时联系课程助教。*

*Wishing you a smooth installation and enjoyable learning! If you have any questions, please contact the course TA promptly.*
