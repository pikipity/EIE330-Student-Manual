# EIE330 FPGA-BASED SYSTEM DESIGN — Windows (WSL) 用户环境安装指南 / Windows (WSL) Setup Guide

> 本指南面向使用 **Windows** 的同学，讲解如何通过 **WSL2（Windows Subsystem for Linux）** 安装 **Ubuntu 22.04**，并配置课程所需的全部软件环境。
> This guide is for students using **Windows**. It explains how to install **Ubuntu 22.04** via **WSL2 (Windows Subsystem for Linux)** and configure all the software required for the course.
>
> 如果你希望使用传统的 VirtualBox 虚拟机方案，请参考：`Setup-Guide-Windows.md`。
> If you prefer the traditional VirtualBox virtual machine approach, please refer to: `Setup-Guide-Windows.md`.
>
> 如果你使用的是 **Mac (Apple Silicon / M 芯片)**，请参考：`Setup-Guide-Mac-MChip.md`。
> If you are using a **Mac (Apple Silicon / M-chip)**, please refer to: `Setup-Guide-Mac-MChip.md`.

---

## 目录 / Table of Contents

1. [WSL 简介与准备工作 / Introduction and Prerequisites](#1-wsl-简介与准备工作--introduction-and-prerequisites)
2. [安装 WSL2 与 Ubuntu 22.04 / Installing WSL2 and Ubuntu 22.04](#2-安装-wsl2-与-ubuntu-2204--installing-wsl2-and-ubuntu-2204)
3. [Windows 与 WSL 之间的文件互访 / File Sharing Between Windows and WSL](#3-windows-与-wsl-之间的文件互访--file-sharing-between-windows-and-wsl)
4. [安装 VS Code 与 GitHub Desktop / Installing VS Code and GitHub Desktop](#4-安装-vs-code-与-github-desktop--installing-vs-code-and-github-desktop)
5. [安装 Verilog-Quiz-System / Installing Verilog-Quiz-System](#5-安装-verilog-quiz-system--installing-verilog-quiz-system)
6. [安装 VGA Simulator / Installing VGA Simulator](#6-安装-vga-simulator--installing-vga-simulator)

---

## 1. WSL 简介与准备工作 / Introduction and Prerequisites

### 1.1 什么是 WSL？/ What is WSL?

**WSL（Windows Subsystem for Linux）** 是微软官方推出的 Linux 子系统。WSL2 在轻量级虚拟机中运行真实的 Linux 内核，让你无需安装 VirtualBox 等虚拟机软件，就能在 Windows 上直接运行 Ubuntu。

**WSL (Windows Subsystem for Linux)** is Microsoft's official Linux subsystem. WSL2 runs a real Linux kernel in a lightweight virtual machine, allowing you to run Ubuntu directly on Windows without installing virtual machine software such as VirtualBox.

与 VirtualBox 方案相比 / Compared with the VirtualBox approach：

- ✅ 无需下载 Ubuntu ISO 镜像，无需安装 VirtualBox / No need to download the Ubuntu ISO or install VirtualBox
- ✅ 启动速度快，资源占用少 / Fast startup and low resource usage
- ✅ Windows 与 Ubuntu 文件系统可直接互相访问 / Direct mutual file system access between Windows and Ubuntu
- ✅ 支持运行 Linux 图形界面应用（WSLg），如 GTKWave、VGA Simulator / Supports Linux GUI applications (WSLg), such as GTKWave and VGA Simulator

### 1.2 系统要求 / System Requirements

| 项目 / Item | 要求 / Requirement |
|------------|-------------------|
| Windows 11 | 任意版本 / Any version |
| Windows 10 | 版本 2004（内部版本 19041）或更高；运行图形界面应用需 21H2 或更高 / Version 2004 (Build 19041) or higher; version 21H2 or higher required for GUI apps |
| 权限 / Permission | 安装过程需要管理员权限 / Administrator rights required for installation |

检查 Windows 版本：按 `Win + R`，输入 `winver`，回车。
To check your Windows version: press `Win + R`, type `winver`, and press Enter.

### 1.3 需要下载的文件 / Files to Download

WSL 方案**不需要**下载 VirtualBox 和 Ubuntu ISO，只需下载以下文件。建议创建一个专门的文件夹（如 `EIE330_Downloads`）存放它们。

The WSL approach does **not** require downloading VirtualBox or the Ubuntu ISO. You only need the following files. It is recommended to create a dedicated folder (e.g., `EIE330_Downloads`) to store them.

| # | 文件名 / File Name | 用途 / Purpose | 下载地址 / Download Link |
|---|-------------------|---------------|-------------------------|
| 1 | VS Code for Windows | 代码编辑器 / Code editor | https://code.visualstudio.com/download → **Windows** 选 `x64` |
| 2 | GitHub Desktop for Windows | Git 图形化管理工具 / Git GUI tool | https://desktop.github.com/download/ → **Download now for Windows** |
| 3 | Verilog Quiz System (`verilog-quiz-linux.zip`) | 课程作业系统 / Course assignment system | https://github.com/pikipity/Verilog-Quiz-System/releases → `verilog-quiz-linux.zip` |
| 4 | VGA Simulator Launcher (`vga-launcher-linux.tar.gz`) | VGA 模拟器启动器 / VGA simulator launcher | https://github.com/pikipity/Simple-VGA-Simulator/releases → `vga-launcher-linux.tar.gz` |
| 5 | Example Projects（可选 / Optional） | 示例项目 / Example projects | https://github.com/pikipity/Simple-VGA-Simulator → Code → Download ZIP |

> 💡 **提示 / Tip**：第 3–4 项是 Linux 软件包，先下载到 Windows 即可（例如放在 Windows 的"下载"文件夹），第 3 节会教你如何把文件从 Windows 复制到 WSL 中。
> Items 3–4 are Linux packages. Just download them to Windows first (e.g., into the Windows "Downloads" folder); Section 3 will show you how to copy files from Windows into WSL.

---

## 2. 安装 WSL2 与 Ubuntu 22.04 / Installing WSL2 and Ubuntu 22.04

### 2.1 安装 WSL / Installing WSL

首先安装 WSL 本体（此时还不安装任何 Linux 系统）。`wsl --install` 会自动完成以下工作：启用"适用于 Linux 的 Windows 子系统"和"虚拟机平台"两项 Windows 功能、下载 WSL2 内核。

First, install WSL itself (no Linux distribution is installed at this stage). The `wsl --install` command automatically does the following: enables the "Windows Subsystem for Linux" and "Virtual Machine Platform" Windows features, and downloads the WSL2 kernel.

1. 右键点击 **开始菜单**，选择 **"终端管理员"**（或 **"Windows PowerShell (管理员)"**）（Right-click the **Start menu** and select **"Terminal (Admin)"** (or **"Windows PowerShell (Admin)"**)）。
2. 在 PowerShell 中依次运行以下命令（Run the following commands in PowerShell one by one）：

   ```powershell
   # 1. 安装 WSL（--no-distribution 表示暂不安装 Linux 发行版）
   #    Install WSL (--no-distribution means no Linux distribution will be installed yet)
   wsl --install --no-distribution

   # 2. 更新 WSL 到最新版本（以获得 WSLg 图形界面支持）
   #    Update WSL to the latest version (to get WSLg GUI support)
   wsl --update

   # 3. 将 WSL2 设为默认版本
   #    Set WSL2 as the default version
   wsl --set-default-version 2

   # 4. 确认默认版本已设为 2（输出中应显示 "默认版本: 2" / "Default Version: 2"）
   #    Confirm the default version is 2 (the output should show "Default Version: 2")
   wsl --status
   ```

3. 全部完成后，**重启电脑**（After everything finishes, **restart your computer**）。

### 2.2 安装 Ubuntu 22.04 / Installing Ubuntu 22.04

重启后，在 WSL 上安装课程要求的 Ubuntu 22.04：

After restarting, install Ubuntu 22.04 (required by the course) on WSL:

1. 打开 PowerShell（无需管理员），运行以下命令（Open PowerShell (no administrator rights needed) and run the following command）：

   ```powershell
   # 安装 Ubuntu 22.04 / Install Ubuntu 22.04
   wsl --install -d Ubuntu-22.04
   ```

   > ⚠️ **版本号必须统一为 22.04！/ The version must be 22.04!**
   > 本课程的 VirtualBox 指南（`Setup-Guide-Windows.md`）使用 Ubuntu 22.04。为保证所有同学的环境一致，本指南同样使用 **22.04**。
   > The course's VirtualBox guide (`Setup-Guide-Windows.md`) uses Ubuntu 22.04. To keep all students' environments consistent, this guide also uses **22.04**.
   >
   > 直接运行 `wsl --install`（不带 `-d` 参数）默认安装的是**最新** LTS 版本（如 24.04），**不是**课程要求的版本，请务必使用上面带 `-d Ubuntu-22.04` 的命令。
   > Running `wsl --install` directly (without the `-d` option) installs the **latest** LTS version (e.g., 24.04) by default, which is **not** the version required by the course. Make sure to use the command above with `-d Ubuntu-22.04`.

2. 等待下载完成，Ubuntu 窗口会自动弹出并开始初始化。如果没有弹出，在开始菜单搜索 "Ubuntu 22.04" 手动打开（Wait for the download to complete; an Ubuntu window will pop up automatically and begin initialization. If it doesn't, search for "Ubuntu 22.04" in the Start menu and open it manually）。
3. 等待几分钟，当出现提示时，创建你的用户账号（Wait a few minutes; when prompted, create your user account）：

   | 项目 / Item | 建议填写 / Suggested Value |
   |------------|---------------------------|
   | UNIX username | `student`（必须小写、无空格）/ (must be lowercase, no spaces) |
   | Password | 设置一个你能记住的密码（输入时不会显示任何字符，这是正常的）/ Set a password you can remember (no characters will be shown while typing, which is normal) |
   | Confirm password | 重复输入密码 / Re-enter the password |

4. 当看到类似 `student@你的电脑名:~$` 的提示符时，说明安装成功！（When you see a prompt like `student@your-pc-name:~$`, the installation is successful!）
5. 在 **PowerShell** 中检查 Ubuntu 22.04 运行的 WSL 版本（In **PowerShell**, check the WSL version that Ubuntu 22.04 runs on）：

   ```powershell
   wsl -l -v
   ```

   预期输出应显示 `Ubuntu-22.04`，且 `VERSION` 一栏为 `2`（The expected output should show `Ubuntu-22.04` with `VERSION` set to `2`）。如果 `VERSION` 显示为 `1`，请运行 `wsl --set-version Ubuntu-22.04 2` 升级（If `VERSION` shows `1`, run `wsl --set-version Ubuntu-22.04 2` to upgrade）。

### 2.3 打开 Ubuntu 并验证安装 / Opening Ubuntu and Verifying the Installation

1. **如何打开（进入）Ubuntu**：以后每次使用，都可以通过以下任一方式进入 Ubuntu（**How to open (enter) Ubuntu**: from now on, you can enter Ubuntu in any of the following ways）：
   - 开始菜单搜索 **"Ubuntu 22.04"**，点击打开 / Search for **"Ubuntu 22.04"** in the Start menu and click to open
   - 在 PowerShell / Windows Terminal 中运行 `wsl` / Run `wsl` in PowerShell / Windows Terminal
   - 在 PowerShell / Windows Terminal 中运行 `wsl -d Ubuntu-22.04`（指定发行版名称）/ Run `wsl -d Ubuntu-22.04` in PowerShell / Windows Terminal (specifying the distribution name)
2. 进入 Ubuntu，确认系统版本（Enter Ubuntu and confirm the system version）：

   ```bash
   # 查看 Ubuntu 版本 / Check Ubuntu version
   lsb_release -a
   # 预期输出包含 / Expected output contains: Description: Ubuntu 22.04.x LTS
   ```

3. 更新软件包列表（Update the package list）：

   ```bash
   # 更新软件包列表 / Update package list
   sudo apt update
   ```

---

## 3. Windows 与 WSL 之间的文件互访 / File Sharing Between Windows and WSL

WSL 与 Windows 的文件系统可以直接互相访问，**无需**像 VirtualBox 那样配置共享文件夹。

WSL and Windows can directly access each other's file systems, so there is **no need** to configure shared folders like in VirtualBox.

### 3.1 在 WSL 中访问 Windows 文件 / Accessing Windows Files from WSL

Windows 的磁盘会自动挂载到 `/mnt/` 目录下。例如，Windows 的 `C:\Users\你的名字\Downloads` 对应 WSL 中的 `/mnt/c/Users/你的名字/Downloads`。

Windows drives are automatically mounted under the `/mnt/` directory. For example, Windows' `C:\Users\YourName\Downloads` corresponds to `/mnt/c/Users/YourName/Downloads` in WSL.

把刚才下载到 Windows "下载" 文件夹的文件复制到 WSL 中：

Copy the files you downloaded to the Windows "Downloads" folder into WSL:

```bash
# 在 WSL 主目录下创建 Downloads 文件夹 / Create a Downloads folder in the WSL home directory
mkdir -p ~/Downloads

# 把文件从 Windows 复制到 WSL（把 <你的Windows用户名> 替换为实际用户名）
# Copy files from Windows to WSL (replace <YourWindowsUserName> with your actual username)
cp /mnt/c/Users/<你的Windows用户名>/Downloads/verilog-quiz-linux.zip ~/Downloads/
cp /mnt/c/Users/<你的Windows用户名>/Downloads/vga-launcher-linux.tar.gz ~/Downloads/
```

### 3.2 在 Windows 中访问 WSL 文件 / Accessing WSL Files from Windows

在 Windows 文件资源管理器的地址栏输入：

Enter the following in the Windows File Explorer address bar:

```
\\wsl$\Ubuntu-22.04\home\student
```

也可以在 WSL 终端中运行以下命令，直接用文件资源管理器打开当前目录：

You can also run the following command in the WSL terminal to open the current directory in File Explorer:

```bash
# 用 Windows 文件资源管理器打开当前目录 / Open the current directory in Windows File Explorer
explorer.exe .
```

> 💡 **建议 / Recommendation**：课程项目文件请放在 WSL 主目录下（如 `~/Projects`），不要放在 `/mnt/c` 里。WSL 访问自身文件系统的速度远快于访问 `/mnt/c`。
> Please keep course project files in the WSL home directory (e.g., `~/Projects`) instead of `/mnt/c`. WSL accesses its own file system much faster than `/mnt/c`.

---

## 4. 安装 VS Code 与 GitHub Desktop / Installing VS Code and GitHub Desktop

> ⚠️ **注意 / Note**：使用 WSL 方案时，**不需要**在 Linux（Ubuntu）环境中安装 VS Code 和 GitHub Desktop。这两款软件都直接安装在 **Windows** 上即可——VS Code 通过官方 WSL 扩展连接 WSL 环境，GitHub Desktop（Windows 版）也可以通过 `\\wsl$` 路径管理 WSL 中的仓库。
> With the WSL approach, you do **not** need to install VS Code or GitHub Desktop inside the Linux (Ubuntu) environment. Both are installed directly on **Windows** — VS Code connects to the WSL environment via the official WSL extension, and GitHub Desktop (Windows version) can also manage repositories in WSL via the `\\wsl$` path.

### 4.1 安装 VS Code / Installing VS Code

VS Code 是课程推荐的代码编辑器，支持 Verilog 语法高亮和插件扩展。

VS Code is the recommended code editor for this course, supporting Verilog syntax highlighting and plugin extensions.

在 WSL 方案中，VS Code 安装在 **Windows** 上，通过官方 **WSL 扩展**直接编辑 WSL 中的文件、使用 WSL 中的终端和工具链，这是微软推荐的使用方式。

In the WSL approach, VS Code is installed on **Windows**. With the official **WSL extension**, you can directly edit files in WSL and use WSL's terminal and toolchain — this is the approach recommended by Microsoft.

**安装步骤 / Installation Steps：**

1. 在 Windows 上运行你下载的 VS Code 安装程序，按向导完成安装（Run the VS Code installer you downloaded on Windows and follow the wizard to complete the installation）。
2. 打开 VS Code，点击左侧的 **扩展（Extensions）** 图标（或按 `Ctrl + Shift + X`）（Open VS Code and click the **Extensions** icon on the left (or press `Ctrl + Shift + X`)）。
3. 搜索并安装 **"WSL"** 扩展（发布者为 **Microsoft**，扩展 ID 为 `ms-vscode-remote.remote-wsl`）（Search for and install the **"WSL"** extension (published by **Microsoft**, extension ID `ms-vscode-remote.remote-wsl`)）。
4. 使用方法：在 Ubuntu 终端中进入你的项目目录，运行（Usage: navigate to your project directory in the Ubuntu terminal and run）：

   ```bash
   # 用 VS Code 打开当前目录 / Open the current directory in VS Code
   code .
   ```

   首次运行时会自动在 WSL 中安装 VS Code Server，请稍等片刻。
   The first run will automatically install the VS Code Server in WSL; please wait a moment.
5. 当 VS Code 窗口左下角显示绿色的 **"WSL: Ubuntu-22.04"** 标志时，说明已成功连接到 WSL 环境（When the green **"WSL: Ubuntu-22.04"** badge appears in the bottom-left corner of the VS Code window, you are successfully connected to the WSL environment）。

### 4.2 安装 GitHub Desktop / Installing GitHub Desktop

GitHub Desktop 提供图形化界面管理 Git 仓库，对于不熟悉命令行的同学非常友好。

GitHub Desktop provides a graphical interface for managing Git repositories, which is very user-friendly for students unfamiliar with the command line.

**安装步骤 / Installation Steps：**

1. 在 Windows 上运行你下载的 GitHub Desktop 安装程序，按向导完成安装（Run the GitHub Desktop installer you downloaded on Windows and follow the wizard to complete the installation）。
2. 安装完成后，在 Windows 开始菜单搜索 **"GitHub Desktop"** 打开（After installation, search for **"GitHub Desktop"** in the Windows Start menu to open it）。

> 💡 **首次使用 GitHub Desktop / First-time use of GitHub Desktop**：你需要登录你的 GitHub 账号。如果没有账号，请先在 https://github.com 注册。
> You need to log in to your GitHub account. If you don't have an account, please register at https://github.com first.
>
> 💡 **管理 WSL 中的仓库 / Managing repositories in WSL**：GitHub Desktop（Windows 版）可以通过 `\\wsl$\Ubuntu-22.04\home\student` 路径打开或克隆 WSL 中的 Git 仓库（在 GitHub Desktop 中选择仓库路径时，在地址栏输入该路径即可）。
> GitHub Desktop (Windows version) can open or clone Git repositories located in WSL via the path `\\wsl$\Ubuntu-22.04\home\student` (enter this path in the address bar when selecting a repository location in GitHub Desktop).

---

## 5. 安装 Verilog-Quiz-System / Installing Verilog-Quiz-System

Verilog Quiz System 是课程的作业/考试系统，用于完成每周的 Verilog 编程练习。

Verilog Quiz System is the course assignment/exam system used to complete weekly Verilog programming exercises.

### 5.1 安装前置依赖 / Installing Prerequisites

在使用 Verilog Quiz System 之前，需要安装两个软件：

Before using Verilog Quiz System, two pieces of software need to be installed:

**1. 安装 Icarus Verilog（Verilog 仿真器）/ Installing Icarus Verilog (Verilog Simulator)**

```bash
# 更新软件包列表 / Update package list
sudo apt-get update
# 安装 Icarus Verilog / Install Icarus Verilog
sudo apt-get install -y iverilog
```

**2. 安装 GTKWave（波形查看器）/ Installing GTKWave (Waveform Viewer)**

```bash
# 安装 GTKWave / Install GTKWave
sudo apt-get install -y gtkwave
```

**验证安装 / Verification：**

```bash
# 验证 iverilog / Verify iverilog
iverilog -v
# 预期输出类似：Icarus Verilog version 12.0 (stable)
# Expected output similar to: Icarus Verilog version 12.0 (stable)

# 验证 GTKWave / Verify GTKWave
gtkwave --version
# 预期输出类似：GTKWave Analyzer version XXX
# Expected output similar to: GTKWave Analyzer version XXX
```

### 5.2 配置 xdg-open/ Configuring xdg-open 

Verilog Quiz System 在"打开文件夹"时会调用系统命令 `xdg-open`，但 WSL 的 Ubuntu 默认没有它（直接安装 `xdg-utils` 也无法在没有桌面环境的 WSL 下正常工作）。因此需要手动创建一个名为 `xdg-open` 的小脚本，把打开请求转发给 Windows 资源管理器（`wslpath` 与 `explorer.exe` 均为 WSL 自带功能，**无需安装任何软件包**）。

Verilog Quiz System calls the system command `xdg-open` when "opening a folder", but WSL's Ubuntu does not have it by default (installing `xdg-utils` directly would not work either, since it cannot function properly under WSL without a desktop environment). Therefore, you need to manually create a small script named `xdg-open` that forwards the open request to Windows Explorer (`wslpath` and `explorer.exe` are built into WSL, so **no packages need to be installed**).

⚠️ **这是一次性的必做步骤**，否则软件内打开文件夹的功能会报错 `Cannot open directory: No such file or directory: 'xdg-open'`。
⚠️ **This is a one-time mandatory step**; otherwise, the "open folder" feature will report the error `Cannot open directory: No such file or directory: 'xdg-open'`.

```bash
# 创建 xdg-open 转发脚本 / Create the xdg-open forwarding script
sudo tee /usr/local/bin/xdg-open << 'EOF'
#!/bin/sh
p="$1"
case "$p" in
  /*) ;;
  *) p="$PWD/$p" ;;
esac
exec explorer.exe "$(wslpath -w "$p")"
EOF

# 添加执行权限 / Add execute permission
sudo chmod +x /usr/local/bin/xdg-open
```

配置完成后，软件内打开文件夹时会在 Windows 资源管理器中弹出对应目录（WSL 内的路径会自动转换为 `\\wsl.localhost\...` 形式）。

After configuration, when the software opens a folder, the corresponding directory will pop up in Windows Explorer (paths inside WSL are automatically converted to the `\\wsl.localhost\...` form).

### 5.3 解压与运行 Verilog-Quiz-System / Extracting and Running Verilog-Quiz-System

1. 确认已按第 3.1 节的方法把 `verilog-quiz-linux.zip` 复制到了 WSL 的 `~/Downloads`（Confirm that you have copied `verilog-quiz-linux.zip` to `~/Downloads` in WSL as described in Section 3.1）。
2. 解压文件（Extract the file）：

   ```bash
   # 进入 Downloads 目录 / Navigate to Downloads directory
   cd ~/Downloads
   # 解压文件 / Unzip the file
   unzip verilog-quiz-linux.zip
   ```

3. 在 WSL 下**无需运行安装脚本**。**每次需要打开 Verilog Quiz System 时**，进入解压后的目录并运行 `verilog-quiz-system`（Under WSL, there is **no need to run the installation script**. **Each time you want to open Verilog Quiz System**, navigate to the extracted directory and run `verilog-quiz-system`）：

   ```bash
   # 进入解压目录 / Enter extracted directory
   cd ~/Downloads/verilog-quiz-linux
   # 启动 Verilog Quiz System / Launch Verilog Quiz System
   ./verilog-quiz-system
   ```

4. 程序窗口会通过 WSLg 以普通 Windows 窗口的形式显示（The program window will appear as a normal Windows window via WSLg）。

> 💡 **提示 / Tip**：程序运行期间请保持终端窗口打开；关闭终端会同时退出程序。
> Keep the terminal window open while the program is running; closing the terminal will also exit the program.

> 📖 使用教程请参考：[Verilog-Quiz-System 官方手册](https://github.com/pikipity/Verilog-Quiz-System/blob/main/Manual%20for%20EIE330%20Students.md)
> 📖 For the user manual, please refer to: [Verilog-Quiz-System Official Manual](https://github.com/pikipity/Verilog-Quiz-System/blob/main/Manual%20for%20EIE330%20Students.md)

---

## 6. 安装 VGA Simulator / Installing VGA Simulator

VGA Simulator 是本课程的重要工具，用于在电脑上模拟 FPGA 开发板的 VGA 显示效果，无需购买实体开发板。

VGA Simulator is an important tool for this course, used to simulate the VGA display effect of an FPGA development board on your computer without needing to purchase physical hardware.

### 6.1 安装前置依赖 / Installing Prerequisites

VGA Simulator 基于 Verilator + SDL2 构建，需要安装以下软件包：

VGA Simulator is built on Verilator + SDL2 and requires the following packages:

```bash
# 1. 更新软件包列表 / Update package list
sudo apt-get update

# 2. 安装编译工具 / Install compilation tools
sudo apt-get install -y build-essential

# 3. 安装 Verilator（Verilog 仿真器）/ Install Verilator (Verilog simulator)
sudo apt-get install -y verilator

# 4. 安装 SDL2（图形库）/ Install SDL2 (graphics library)
sudo apt-get install -y libsdl2-dev

# 5. 安装 git（版本控制工具，推荐）/ Install git (version control tool, recommended)
sudo apt-get install -y git

# 6. 安装 zenity（图形对话框工具，VGA Simulator 中"选择文件夹"按钮依赖它）
#    Install zenity (GUI dialog tool, required by the "select folder" button in VGA Simulator)
sudo apt-get install -y zenity
```

> 💡 安装过程可能需要 5-10 分钟，取决于网络速度。如果提示 "Do you want to continue? [Y/n]"，输入 `Y` 然后回车。
> 💡 The installation may take 5-10 minutes depending on network speed. If prompted "Do you want to continue? [Y/n]", type `Y` and press Enter.

**如果安装 `libsdl2-dev` 遇到版本错误：/ If you encounter version errors when installing `libsdl2-dev`:**

```bash
# 添加 Ubuntu 22.04 (jammy) 官方更新源 / Add Ubuntu 22.04 (jammy) official update sources
sudo tee -a /etc/apt/sources.list << 'EOF'
deb http://archive.ubuntu.com/ubuntu jammy-updates main universe
deb http://security.ubuntu.com/ubuntu jammy-security main universe
EOF

# 更新并重新安装 / Update and reinstall
sudo apt update
sudo apt install -y libsdl2-dev
```

### 6.2 验证安装 / Verification

安装完成后，验证所有工具是否正确安装：

After installation, verify that all tools are correctly installed:

```bash
# 检查 Verilator / Check Verilator
verilator --version

# 检查 SDL2 / Check SDL2
sdl2-config --version

# 检查 GCC / Check GCC
gcc --version

# 检查 Make / Check Make
make --version
```

如果所有命令都返回版本信息，说明安装成功！

If all commands return version information, the installation is successful!

### 6.3 解压与运行 VGA Simulator / Extracting and Running VGA Simulator

1. 确认已按第 3.1 节的方法把 `vga-launcher-linux.tar.gz` 复制到了 WSL 的 `~/Downloads`（Confirm that you have copied `vga-launcher-linux.tar.gz` to `~/Downloads` in WSL as described in Section 3.1）。
2. 解压文件（Extract the file）：

   ```bash
   # 进入 Downloads 目录 / Navigate to Downloads directory
   cd ~/Downloads
   # 解压文件 / Extract the archive
   tar -xzf vga-launcher-linux.tar.gz
   ```

3. 在 WSL 下**无需运行安装脚本**。**每次需要打开 VGA Simulator 时**，进入解压后的目录并运行 `vga_launcher`（Under WSL, there is **no need to run the installation script**. **Each time you want to open VGA Simulator**, navigate to the extracted directory and run `vga_launcher`）：

   ```bash
   # 进入解压目录 / Enter extracted directory
   cd ~/Downloads/vga-launcher-linux
   # 启动 VGA Simulator / Launch VGA Simulator
   ./vga_launcher
   ```

4. 程序窗口会通过 WSLg 以普通 Windows 窗口的形式显示（The program window will appear as a normal Windows window via WSLg）。

> 💡 **提示 / Tip**：程序运行期间请保持终端窗口打开；关闭终端会同时退出程序。
> Keep the terminal window open while the program is running; closing the terminal will also exit the program.

> 📖 使用教程请参考：[Simple-VGA-Simulator 官方手册](https://github.com/pikipity/Simple-VGA-Simulator/blob/main/Manual%20for%20EIE330%20Students.md)
> 📖 For the user manual, please refer to: [Simple-VGA-Simulator Official Manual](https://github.com/pikipity/Simple-VGA-Simulator/blob/main/Manual%20for%20EIE330%20Students.md)

---

## 故障排除 / Troubleshooting

### Q1: PowerShell 提示 `wsl` 不是命令 / 无法识别 `wsl --install`

**原因 / Cause**：Windows 版本过旧，不支持一键安装命令。
The Windows version is too old and does not support the one-command installation.

**解决 / Solution**：
1. 按 `Win + R` 输入 `winver` 检查版本，需要 **Windows 10 版本 2004（内部版本 19041）** 或更高（Press `Win + R` and type `winver` to check the version; **Windows 10 version 2004 (Build 19041)** or higher is required）。
2. 通过 **设置 → Windows 更新** 把系统升级到最新版本（Upgrade your system to the latest version via **Settings → Windows Update**）。
3. 如果仍然不行，请参考微软官方文档手动安装：https://learn.microsoft.com/windows/wsl/install-manual（If it still doesn't work, refer to Microsoft's official documentation for manual installation: https://learn.microsoft.com/windows/wsl/install-manual）。

### Q2: 启动 Ubuntu 时报错 `0x80370102` 或提示"请启用虚拟机平台"

**原因 / Cause**：CPU 虚拟化未开启，或所需的 Windows 功能未启用。
CPU virtualization is not enabled, or the required Windows features are not turned on.

**解决 / Solution**：
1. 以管理员身份打开 PowerShell，运行以下命令启用所需功能（Open PowerShell as Administrator and run the following commands to enable the required features）：

   ```powershell
   dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
   dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
   ```

   然后**重启电脑**（Then **restart your computer**）。
2. 如果重启后仍报错，需要进入 BIOS 启用虚拟化：重启电脑，进入 BIOS 设置（通常按 `F2`、`F10` 或 `Del`），找到 **Intel VT-x** 或 **AMD-V** 选项并启用，保存退出（If the error persists after restarting, enable virtualization in BIOS: restart your computer, enter BIOS setup (usually by pressing `F2`, `F10`, or `Del`), find the **Intel VT-x** or **AMD-V** option and enable it, then save and exit）。

### Q3: 图形界面应用（如 GTKWave、VGA Simulator）无法打开

**解决 / Solution**：
1. 在 PowerShell（管理员）中更新 WSL 到最新版本以获得 WSLg 支持，然后重新打开 Ubuntu（Update WSL to the latest version in PowerShell (Admin) to get WSLg support, then reopen Ubuntu）：

   ```powershell
   wsl --update
   wsl --shutdown
   ```

2. Windows 10 用户请确认系统版本为 **21H2** 或更高（`Win + R` → `winver`）；Windows 11 任意版本均可（Windows 10 users: confirm your system is **21H2** or higher (`Win + R` → `winver`); all Windows 11 versions work）。
3. 在 Ubuntu 终端检查显示环境变量是否有输出（Check in the Ubuntu terminal whether the display environment variable has output）：

   ```bash
   echo $DISPLAY
   # 预期输出类似 / Expected output similar to: :0
   ```

### Q4: WSL 内无法访问网络 / `apt` 下载失败

**解决 / Solution**：
1. 确认 Windows 主机能正常上网（Confirm that the Windows host has a working Internet connection）。
2. 在 PowerShell 中运行 `wsl --shutdown`，然后重新打开 Ubuntu 重试（Run `wsl --shutdown` in PowerShell, then reopen Ubuntu and try again）。
3. 如果 Windows 上使用了代理或 VPN 软件，可能会影响 WSL 的网络，尝试暂时关闭后重试（If you use proxy or VPN software on Windows, it may affect WSL's network; try temporarily disabling it and retry）。

### Q5: 忘记了 Ubuntu 的密码

**解决 / Solution**：在 PowerShell 中运行以下命令，以 root 身份进入 Ubuntu（Run the following command in PowerShell to enter Ubuntu as root）：

```powershell
wsl -d Ubuntu-22.04 -u root
```

然后在 Ubuntu 中重置密码（把 `student` 替换为你的用户名），完成后输入 `exit` 退出（Then reset the password in Ubuntu (replace `student` with your username); type `exit` when done）：

```bash
# 重置密码 / Reset password
passwd student
```

重新打开 Ubuntu 即可使用新密码（Reopen Ubuntu to use the new password）。

### Q6: 点击"选择文件夹"按钮时报错 `Couldn't find the executable zenity in the path`

**原因 / Cause**：VGA Simulator 的图形界面基于 Flutter 构建，其文件/文件夹选择对话框依赖系统外部程序 `zenity`，而 WSL 的 Ubuntu 默认未安装。
The GUI of VGA Simulator is built with Flutter, whose file/folder picker dialog relies on the external system program `zenity`, which is not installed in WSL's Ubuntu by default.

**解决 / Solution**：

```bash
# 安装 zenity 后重新运行程序即可 / Install zenity, then rerun the program
sudo apt update
sudo apt install -y zenity
```

### Q7: 程序启动后任务栏出现新图标，但窗口不显示

**原因 / Cause**：WSLg 偶发的显示异常——程序进程已在运行，但窗口未能正常呈现。
An occasional WSLg display glitch — the program process is already running, but its window fails to appear.

**解决 / Solution**：在 PowerShell 中关闭所有 WSL 实例，然后重新打开 Ubuntu 并再次启动程序（Shut down all WSL instances in PowerShell, then reopen Ubuntu and launch the program again）：

```powershell
wsl --shutdown
```

> ⚠️ `wsl --shutdown` 会关闭所有正在运行的 WSL 程序和终端，请先保存好正在编辑的文件。
> ⚠️ `wsl --shutdown` closes all running WSL programs and terminals; please save any files you are editing first.

---

*祝你安装顺利，学习愉快！如有问题，请及时联系课程助教。*
*Wish you a smooth installation and happy learning! If you have any questions, please contact the course TA in time.*
