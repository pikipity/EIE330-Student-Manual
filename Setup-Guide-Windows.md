# EIE330 FPGA-BASED SYSTEM DESIGN — Windows 用户环境安装指南 / Windows Setup Guide

> 本指南面向使用 **Windows** 的同学，讲解如何在 VirtualBox 上安装 **Ubuntu 22.04 AMD64 Desktop**，并配置课程所需的全部软件环境。
> This guide is for students using **Windows**. It explains how to install **Ubuntu 22.04 AMD64 Desktop** on VirtualBox and configure all the software required for the course.
>
> 如果你使用的是 **Mac (Apple Silicon / M 芯片)**，请参考另一份文档：`Setup-Guide-Mac-MChip.md`。
> If you are using a **Mac (Apple Silicon / M-chip)**, please refer to the other document: `Setup-Guide-Mac-MChip.md`.
>
> 如果你不想安装 VirtualBox，也可以使用 WSL 方案：`Setup-Guide-Windows-WSL.md`。
> If you don't want to install VirtualBox, you can also use the WSL approach: `Setup-Guide-Windows-WSL.md`.

---

## 目录 / Table of Contents

1. [准备工作：需要下载的文件 / Prerequisites: Files to Download](#1-准备工作需要下载的文件--prerequisites-files-to-download)
2. [在 VirtualBox 上安装 Ubuntu / Installing Ubuntu on VirtualBox](#2-在-virtualbox-上安装-ubuntu--installing-ubuntu-on-virtualbox)
3. [安装 Guest Additions 与设置共享文件夹 / Installing Guest Additions and Setting Up Shared Folders](#3-安装-guest-additions-与设置共享文件夹--installing-guest-additions-and-setting-up-shared-folders)
4. [安装 VS Code 与 GitHub Desktop / Installing VS Code and GitHub Desktop](#4-安装-vs-code-与-github-desktop--installing-vs-code-and-github-desktop)
5. [安装 Verilog-Quiz-System / Installing Verilog-Quiz-System](#5-安装-verilog-quiz-system--installing-verilog-quiz-system)
6. [安装 VGA Simulator / Installing VGA Simulator](#6-安装-vga-simulator--installing-vga-simulator)

---

## 1. 准备工作：需要下载的文件 / Prerequisites: Files to Download

在开始安装前，请先下载以下文件。建议创建一个专门的文件夹（如 `EIE330_Downloads`）存放它们。

Before starting the installation, please download the following files. It is recommended to create a dedicated folder (e.g., `EIE330_Downloads`) to store them.

| # | 文件名 / File Name | 用途 / Purpose | 下载地址 / Download Link |
|---|-------------------|---------------|-------------------------|
| 1 | VirtualBox for Windows | 虚拟机软件 / Virtual machine software | https://www.virtualbox.org/wiki/Downloads → **Windows hosts** |
| 2 | Ubuntu 22.04 AMD64 Desktop ISO | 操作系统镜像（~4-5 GB）/ Operating system image (~4-5 GB) | https://releases.ubuntu.com/22.04/ → **64-bit PC (AMD64) desktop image** |
| 3 | VS Code (x64 .deb) | 代码编辑器 / Code editor | https://code.visualstudio.com/download → `.deb` 选 `x64` |
| 4 | GitHub Desktop (amd64 .deb) | Git 图形化管理工具 / Git GUI tool | https://github.com/shiftkey/desktop/releases/tag/release-3.4.13-linux1 → `GitHubDesktop-linux-amd64-3.4.13-linux1.deb` |
| 5 | Verilog Quiz System (`verilog-quiz-linux.zip`) | 课程作业系统 / Course assignment system | https://github.com/pikipity/Verilog-Quiz-System/releases → `verilog-quiz-linux.zip` |
| 6 | VGA Simulator Launcher (`vga-launcher-linux.tar.gz`) | VGA 模拟器启动器 / VGA simulator launcher | https://github.com/pikipity/Simple-VGA-Simulator/releases → `vga-launcher-linux.tar.gz` |
| 7 | Example Projects（可选 / Optional） | 示例项目 / Example projects | https://github.com/pikipity/Simple-VGA-Simulator → Code → Download ZIP |

> 💡 **提示 / Tip**：如果你在中国内地，下载速度可能较慢。Ubuntu ISO 可以考虑使用清华镜像源：https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/22.04/
> If you are in mainland China, download speeds may be slow. Consider using the Tsinghua mirror for the Ubuntu ISO: https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/22.04/
>
> 进入页面后，请下载文件名类似 `ubuntu-22.04.x-desktop-amd64.iso` 的文件（`x` 为补丁版本号，下载最新的即可）。
> After entering the page, please download the file named similarly to `ubuntu-22.04.x-desktop-amd64.iso` (`x` is the patch version number; download the latest one).

---

## 2. 在 VirtualBox 上安装 Ubuntu / Installing Ubuntu on VirtualBox

### 2.1 安装 VirtualBox / Installing VirtualBox

1. 双击下载的 `VirtualBox-7.x.x-Win.exe` 安装程序（Double-click the downloaded `VirtualBox-7.x.x-Win.exe` installer）。
2. 按照向导提示一路点击 **Next** → **Install** → **Finish**（Follow the wizard prompts and click **Next** → **Install** → **Finish**）。
3. 安装完成后，打开 VirtualBox（After installation, open VirtualBox）。

### 2.2 创建虚拟机 / Creating a Virtual Machine

1. 打开 VirtualBox，点击 **"New"**（蓝色新建按钮）（Open VirtualBox and click **"New"** (the blue New button)）。
2. 配置基本信息（Configure basic information）：

   | 项目 / Item | 建议填写 / Suggested Value |
   |------------|---------------------------|
   | Name | `Ubuntu-EIE330` |
   | Folder | 选择一个磁盘空间充足的文件夹（建议预留 100GB+）/ Choose a folder with sufficient disk space (recommended 100GB+) |
   | ISO Image | 点击下拉框 → **Other...** → 选择你下载的 `ubuntu-22.04.x-desktop-amd64.iso` / Click dropdown → **Other...** → Select your downloaded `ubuntu-22.04.x-desktop-amd64.iso` |
   | Type | Linux |
   | Version | Ubuntu (64-bit) |

3. 配置硬件（Hardware）（Configure hardware）：

   | 项目 / Item | 建议值 / Suggested Value |
   |------------|------------------------|
   | Base Memory | **4096 MB (4GB)** 或更多 / or more |
   | Processors | **2 核（cores）** 或更多 / or more |

4. 配置虚拟硬盘（Hard Disk）（Configure virtual hard disk）：

   | 项目 / Item | 建议值 / Suggested Value |
   |------------|------------------------|
   | Disk Size | **100.00 GB** |
   | Hard Disk File Type | VDI (VirtualBox Disk Image) |
   | Storage | **Dynamically allocated（动态分配，节省实际占用空间）** / (dynamically allocated, saves actual occupied space) |

5. 点击 **Finish**，虚拟机创建完成（Click **Finish**; the virtual machine creation is complete）。

### 2.3 安装 Ubuntu 系统 / Installing the Ubuntu System

1. 选中刚才创建的虚拟机，点击 **"Start"** 启动（Select the VM you just created and click **"Start"** to launch it）。
2. 在启动菜单中选择 **"Try or Install Ubuntu"**，按回车（Select **"Try or Install Ubuntu"** in the boot menu and press Enter）。
3. 进入安装界面后（After entering the installation interface）：
   - **语言（Language）**：选择 "中文(简体)" 或 "English"（推荐初学者使用中文）/ Select "Chinese (Simplified)" or "English" (recommended for beginners: Chinese)
   - **键盘布局（Keyboard layout）**：选择 "Chinese" 或 "English (US)" / Select "Chinese" or "English (US)"
4. 在 **"更新和其他软件"** 页面（On the **"Updates and other software"** page）：
   - 选择 **"正常安装"** (Normal installation) / Select **"Normal installation"**
   - ✅ 勾选 **"安装第三方软件"** (Install third-party software for graphics and Wi-Fi hardware) / ✅ Check **"Install third-party software for graphics and Wi-Fi hardware"**
5. 在 **"安装类型"** 页面（On the **"Installation type"** page）：
   - 选择 **"清除整个磁盘并安装 Ubuntu"** (Erase disk and install Ubuntu) / Select **"Erase disk and install Ubuntu"**
   - ⚠️ **不用担心！这只影响虚拟磁盘，完全不会影响你的 Windows 系统！**
   - ⚠️ **Don't worry! This only affects the virtual disk and will not impact your Windows system at all!**
6. 选择时区：**Shanghai**（或你所在城市）/ Select timezone: **Shanghai** (or your city)
7. 创建用户（Create user）：

   | 项目 / Item | 建议填写 / Suggested Value |
   |------------|---------------------------|
   | 姓名 / Name | 你的名字 / Your name |
   | 计算机名 / Computer name | `ubuntu-eie330` |
   | 用户名 / Username | `student`（或你喜欢的名字）/ (or your preferred name) |
   | 密码 / Password | 设置一个你能记住的密码 / Set a password you can remember |
   | 确认密码 / Confirm password | 重复输入密码 / Re-enter the password |
   | 登录方式 / Login method | 选择 **"需要密码才能登录"** / Select **"Require my password to log in"** |

8. 点击 **"继续"**，等待安装完成（约 10-20 分钟，取决于电脑性能）（Click **"Continue"** and wait for the installation to complete (approx. 10-20 minutes, depending on computer performance)）。
9. 安装完成后，点击 **"现在重启"**（After installation, click **"Restart Now"**）。
10. 重启时可能会提示移除安装介质（`Please remove the installation medium, then press ENTER`）（During restart, you may be prompted to remove the installation medium (`Please remove the installation medium, then press ENTER`)）：
    - 在 VirtualBox 菜单栏点击 `Devices → Optical Drives`，检查菜单中是否显示 `Remove disk from virtual drive`（In the VirtualBox menu bar, click `Devices → Optical Drives` and check if `Remove disk from virtual drive` is shown）：
      - 如果有，说明 ISO 尚未移除，点击它移除安装介质（If present, the ISO has not been removed yet; click it to remove the installation medium）。
      - 如果显示的是 `Insert disk...` 或呈灰色，说明 ISO 已经自动移除（If `Insert disk...` is shown or grayed out, the ISO has been automatically removed）。
    - 确认安装介质已移除后，回到虚拟机窗口按回车继续重启（After confirming the installation medium has been removed, return to the VM window and press Enter to continue restarting）。

---

## 3. 安装 Guest Additions 与设置共享文件夹 / Installing Guest Additions and Setting Up Shared Folders

### 3.1 安装 Guest Additions / Installing Guest Additions

Guest Additions 是 VirtualBox 的增强工具包，安装后可以：
Guest Additions is VirtualBox's enhancement package. After installation, it enables:

- 让虚拟机支持全屏显示和自动调整分辨率 / Full-screen display and automatic resolution adjustment for the VM
- 实现主机和虚拟机之间的剪贴板共享 / Clipboard sharing between the host and the VM
- 启用共享文件夹功能 / Shared folder functionality

**安装步骤 / Installation Steps：**

1. 启动 Ubuntu 虚拟机，登录进入桌面（Start the Ubuntu VM and log in to the desktop）。
2. 打开终端（`Ctrl + Alt + T`），先安装 Guest Additions 所需的编译依赖（Open a terminal (`Ctrl + Alt + T`) and first install the compilation dependencies required by Guest Additions）：
   ```bash
   # 更新软件包列表 / Update package list
   sudo apt update
   # 安装编译依赖 / Install compilation dependencies
   sudo apt install -y build-essential dkms linux-headers-$(uname -r)
   ```
3. 在 VirtualBox 菜单栏点击（In the VirtualBox menu bar, click）：
   ```
   Devices → Insert Guest Additions CD Image...
   ```
   （设备 → 插入 Guest Additions CD 镜像...）
   (Devices → Insert Guest Additions CD Image...)
4. Ubuntu 桌面会弹出一个光盘图标，双击打开（A CD icon will appear on the Ubuntu desktop; double-click to open it）。
5. 在打开的文件夹中，**右键点击空白处** → **"Open in Terminal"**（在终端中打开）（In the opened folder, **right-click on empty space** → **"Open in Terminal"**）。
6. 在终端中运行安装脚本（Run the installation script in the terminal）：
   ```bash
   # 运行 Guest Additions 安装脚本 / Run Guest Additions installer
   sudo ./VBoxLinuxAdditions.run
   ```
7. 输入你的密码（输入时不会显示任何字符，这是正常的），按回车（Enter your password (no characters will be shown while typing, which is normal) and press Enter）。
8. 等待安装完成，出现 `Press Return to close this window` 时按回车（Wait for the installation to complete; when `Press Return to close this window` appears, press Enter）。
9. 重启虚拟机使增强功能生效（Restart the VM for the enhancements to take effect）：
   ```bash
   # 重启虚拟机 / Reboot the VM
   sudo reboot
   ```

### 3.2 设置共享文件夹 / Setting Up Shared Folders

共享文件夹让你可以方便地在 Windows 和 Ubuntu 之间传输文件。
Shared folders allow you to conveniently transfer files between Windows and Ubuntu.

**步骤 / Steps：**

1. **在 Windows 上创建一个文件夹** 作为共享文件夹，例如 `D:\SharedVM`（**Create a folder in Windows** to serve as the shared folder, e.g., `D:\SharedVM`）。
2. **关闭 Ubuntu 虚拟机**（完全关闭，不是挂起）（**Shut down the Ubuntu VM** (completely shut down, not suspend)）。
3. 在 VirtualBox 主界面，选中虚拟机，点击 **"Settings"**（设置）（In the VirtualBox main window, select the VM and click **"Settings"**）。
4. 选择左侧的 **"Shared Folders"**（共享文件夹）→ 点击右侧的 **"+"** 按钮（Select **"Shared Folders"** on the left → click the **"+"** button on the right）。
5. 配置共享文件夹（Configure the shared folder）：
   - **Folder Path**: 点击下拉箭头 → **Other...** → 选择刚才创建的 `D:\SharedVM` / Click dropdown → **Other...** → Select the `D:\SharedVM` you just created
   - **Folder Name**: 填写 `shared` / Enter `shared`
   - ✅ 勾选 **Auto-mount**（自动挂载）/ ✅ Check **Auto-mount**
   - ✅ 勾选 **Make Permanent**（永久生效）/ ✅ Check **Make Permanent**
6. 点击 **OK** 保存设置，启动虚拟机（Click **OK** to save the settings and start the VM）。
7. 在 Ubuntu 终端中运行以下命令（将当前用户加入 `vboxsf` 组）（Run the following command in the Ubuntu terminal to add the current user to the `vboxsf` group）：
   ```bash
   # 将当前用户加入 vboxsf 组 / Add current user to vboxsf group
   sudo usermod -aG vboxsf $USER
   ```
8. **重启虚拟机**（**Restart the VM**）：
   ```bash
   # 重启虚拟机 / Reboot the VM
   sudo reboot
   ```
9. 重启后，共享文件夹会自动挂载到 `/media/sf_shared`（After restart, the shared folder will be automatically mounted at `/media/sf_shared`）。

> ✅ 现在你可以在 Ubuntu 的 `/media/sf_shared` 文件夹和 Windows 的 `D:\SharedVM` 文件夹之间自由传输文件了！
> ✅ Now you can freely transfer files between Ubuntu's `/media/sf_shared` folder and Windows's `D:\SharedVM` folder!

---

## 4. 安装 VS Code 与 GitHub Desktop / Installing VS Code and GitHub Desktop

### 4.1 安装 VS Code / Installing VS Code

VS Code 是课程推荐的代码编辑器，支持 Verilog 语法高亮和插件扩展。
VS Code is the recommended code editor for this course, supporting Verilog syntax highlighting and plugin extensions.

**安装步骤 / Installation Steps：**

1. 将你下载的 VS Code `.deb` 安装包（文件名类似 `code_xxx_amd64.deb`）复制到 Ubuntu 中（可以通过共享文件夹或直接拖放）（Copy the downloaded VS Code `.deb` package (filename similar to `code_xxx_amd64.deb`) into Ubuntu (via shared folder or drag-and-drop)）。
2. 在 Ubuntu 中打开终端（`Ctrl + Alt + T`）（Open a terminal in Ubuntu (`Ctrl + Alt + T`)）。
3. 进入存放安装包的目录（假设在 Downloads）（Navigate to the directory containing the package (assuming Downloads)）：
   ```bash
   # 进入 Downloads 目录 / Navigate to Downloads directory
   cd ~/Downloads
   ```
4. 安装 VS Code（Install VS Code）：
   ```bash
   # 安装 VS Code / Install VS Code
   sudo apt install ./code_*.deb -y
   ```
5. 安装完成后，你可以在应用菜单中搜索 "Visual Studio Code" 打开（After installation, you can search for "Visual Studio Code" in the applications menu to open it）。

### 4.2 安装 GitHub Desktop / Installing GitHub Desktop

GitHub Desktop 提供图形化界面管理 Git 仓库，对于不熟悉命令行的同学非常友好。
GitHub Desktop provides a graphical interface for managing Git repositories, which is very user-friendly for students unfamiliar with the command line.

**安装步骤 / Installation Steps：**

1. 将你下载的 GitHub Desktop `.deb` 安装包（`GitHubDesktop-linux-amd64-3.4.13-linux1.deb`）复制到 Ubuntu 中（可以通过共享文件夹或直接拖放）（Copy the downloaded GitHub Desktop `.deb` package (`GitHubDesktop-linux-amd64-3.4.13-linux1.deb`) into Ubuntu (via shared folder or drag-and-drop)）。
2. 在 Ubuntu 中打开终端（`Ctrl + Alt + T`）（Open a terminal in Ubuntu (`Ctrl + Alt + T`)）。
3. 进入存放安装包的目录（假设在 Downloads）（Navigate to the directory containing the package (assuming Downloads)）：
   ```bash
   # 进入 Downloads 目录 / Navigate to Downloads directory
   cd ~/Downloads
   ```
4. 安装 GitHub Desktop（Install GitHub Desktop）：
   ```bash
   # 安装 GitHub Desktop / Install GitHub Desktop
   sudo apt install ./GitHubDesktop-linux-amd64-3.4.13-linux1.deb -y
   ```
5. 如果在安装过程中提示缺少依赖，运行以下命令修复（If the installation reports missing dependencies, run the following command to fix it）：
   ```bash
   # 修复缺失的依赖 / Fix broken dependencies
   sudo apt --fix-broken install -y
   ```
6. 安装完成后，在应用菜单中搜索 "GitHub Desktop" 打开（After installation, search for "GitHub Desktop" in the applications menu to open it）。

> 💡 **首次使用 GitHub Desktop / First-time use of GitHub Desktop**：你需要登录你的 GitHub 账号。如果没有账号，请先在 https://github.com 注册。
> You need to log in to your GitHub account. If you don't have an account, please register at https://github.com first.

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

### 5.2 安装 Verilog-Quiz-System / Installing Verilog-Quiz-System

1. 将你下载的 `verilog-quiz-linux.zip` 复制到 Ubuntu（如放到 `~/Downloads`）（Copy the downloaded `verilog-quiz-linux.zip` to Ubuntu (e.g., into `~/Downloads`)）。
2. 打开终端，解压文件（Open a terminal and extract the file）：
   ```bash
   # 进入 Downloads 目录 / Navigate to Downloads directory
   cd ~/Downloads
   # 解压文件 / Unzip the file
   unzip verilog-quiz-linux.zip
   ```
3. 进入解压后的目录，运行安装脚本（Enter the extracted directory and run the installation script）：
   ```bash
   # 进入解压目录 / Enter extracted directory
   cd verilog-quiz-linux
   # 运行安装脚本 / Run installation script
   ./install.sh
   ```
4. 安装完成后，在应用菜单中搜索 "Verilog Quiz System" 即可找到并启动程序（After installation, search for "Verilog Quiz System" in the applications menu to find and launch the program）。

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
```

> 💡 安装过程可能需要 5-10 分钟，取决于网络速度。如果提示 "Do you want to continue? [Y/n]"，输入 `Y` 然后回车。
> 💡 The installation may take 5-10 minutes depending on network speed. If prompted "Do you want to continue? [Y/n]", type `Y` and press Enter.

**如果安装 `libsdl2-dev` 遇到版本错误：/ If you encounter version errors when installing `libsdl2-dev`:**

```bash
# 添加 Ubuntu 官方更新源 / Add Ubuntu official update sources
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

### 6.3 安装 VGA Simulator / Installing VGA Simulator

1. 将你下载的 `vga-launcher-linux.tar.gz` 复制到 Ubuntu（如放到 `~/Downloads`）（Copy the downloaded `vga-launcher-linux.tar.gz` to Ubuntu (e.g., into `~/Downloads`)）。
2. 打开终端，解压文件（Open a terminal and extract the file）：
   ```bash
   # 进入 Downloads 目录 / Navigate to Downloads directory
   cd ~/Downloads
   # 解压文件 / Extract the archive
   tar -xzf vga-launcher-linux.tar.gz
   ```
3. 进入解压后的目录，运行安装脚本（Enter the extracted directory and run the installation script）：
   ```bash
   # 进入解压目录 / Enter extracted directory
   cd vga-launcher-linux
   # 运行安装脚本 / Run installation script
   ./install.sh
   ```
4. 安装完成后，在应用菜单中搜索 "Simple VGA Simulator" 即可找到并启动程序（After installation, search for "Simple VGA Simulator" in the applications menu to find and launch the program）。

> 📖 使用教程请参考：[Simple-VGA-Simulator 官方手册](https://github.com/pikipity/Simple-VGA-Simulator/blob/main/Manual%20for%20EIE330%20Students.md)
> 📖 For the user manual, please refer to: [Simple-VGA-Simulator Official Manual](https://github.com/pikipity/Simple-VGA-Simulator/blob/main/Manual%20for%20EIE330%20Students.md)

---

## 故障排除 / Troubleshooting

### Q1: VirtualBox 启动虚拟机时提示 "VT-x is disabled"

**原因 / Cause**：BIOS 中未启用虚拟化技术。
Virtualization technology is not enabled in the BIOS.

**解决 / Solution**：重启电脑，进入 BIOS 设置（通常按 `F2`、`F10` 或 `Del`），找到 **Intel VT-x** 或 **AMD-V** 选项并启用，保存退出。
Restart your computer, enter BIOS setup (usually by pressing `F2`, `F10`, or `Del`), find the **Intel VT-x** or **AMD-V** option and enable it, then save and exit.

### Q2: Ubuntu 安装后分辨率无法调整 / 不能全屏

**原因 / Cause**：Guest Additions 未正确安装。
Guest Additions was not installed correctly.

**解决 / Solution**：
1. 确认已在 VirtualBox 菜单点击 **Devices → Insert Guest Additions CD Image...**（Confirm that you clicked **Devices → Insert Guest Additions CD Image...** in the VirtualBox menu）
2. 在终端中手动运行（Manually run in the terminal）：`sudo /media/$USER/VBox_GAs_*/VBoxLinuxAdditions.run`
3. 重启虚拟机（Restart the VM）

### Q3: 共享文件夹提示权限不足

**解决 / Solution**：
```bash
# 确认当前用户已在 vboxsf 组 / Confirm current user is in vboxsf group
sudo usermod -aG vboxsf $USER

# 必须完全重启虚拟机（不是注销）/ Must fully restart the VM (not just log out)
sudo reboot
```

### Q4: 安装 `.deb` 包时提示缺少依赖

**解决 / Solution**：
```bash
# 修复缺失的依赖 / Fix broken dependencies
sudo apt --fix-broken install -y
```

### Q5: 启动虚拟机时报错 "Error in supR3HardenedWinReSpawn" / "VERR_INVALID_NAME (-104)"

**现象 / Symptom**：启动虚拟机时弹出错误框（An error dialog pops up when starting the VM）：

```
VirtualBox - Error in supR3HardenedWinReSpawn
Error relaunching VirtualBox VM process: 5 ... (rc=-104)
where: supR3HardenedWinReSpawn what: 5 VERR_INVALID_NAME (-104) - Invalid (malformed) file/path name.
```

**原因 / Cause**：最常见的原因是电脑上的**游戏反作弊 / 安全类内核驱动**（如完美世界竞技平台、腾讯 ACE、无畏契约 Vanguard、米哈游游戏反作弊、游戏加速器等）拦截了 VirtualBox 创建虚拟机进程；少数情况下也可能由虚拟机路径含中文/特殊字符、VirtualBox 加固组件损坏或杀毒软件拦截引起。
The most common cause is that **game anti-cheat / security kernel drivers** on the host (e.g., Perfect World Arena, Tencent ACE, Riot Vanguard, miHoYo anti-cheat, game accelerator drivers) block VirtualBox from creating the VM process; in some cases it can also be caused by a VM path containing Chinese/special characters, corrupted VirtualBox hardened components, or antivirus blocking.

**解决 / Solution**：

1. **确认原因 / Confirm the cause**：打开虚拟机目录下的 `Logs\VBoxHardening.log`，从下往上查找（Open `Logs\VBoxHardening.log` in the VM folder and search from the bottom up）：
   - 若看到 `supR3HardenedWinFindAdversaries: 0x0` 和 `Error -104 in supR3HardenedWinReSpawn`，说明 VirtualBox 自检通过，是外部驱动拦截了进程创建，继续第 2 步 / If you see `supR3HardenedWinFindAdversaries: 0x0` followed by `Error -104 in supR3HardenedWinReSpawn`, VirtualBox's self-check passed and an external driver is blocking the process creation — continue with step 2.
   - 若 `supR3HardenedWinFindAdversaries: 0x…` 为**非 0** 值，说明存在杀毒软件 / DLL 注入干扰，转第 4 步中的杀毒软件方案 / If `supR3HardenedWinFindAdversaries: 0x…` is **non-zero**, it indicates antivirus / DLL injection interference — go to the antivirus item in step 4.
2. **查找嫌疑驱动 / Find the suspect driver**：用管理员 PowerShell 运行（Run in an administrator PowerShell）：
   ```powershell
   Get-CimInstance Win32_SystemDriver |
     Where-Object { $_.State -eq 'Running' -and $_.PathName -notmatch 'System32\\(drivers|DriverStore)' } |
     Select-Object Name, DisplayName, PathName
   ```
   已知会导致该问题的驱动 / Drivers known to cause this issue:

   | 驱动 / Driver | 来源 / Source |
   |---|---|
   | `MessageTransfer` | 完美世界竞技平台（CS 完美平台）/ Perfect World Arena (CS) |
   | `ACE-BOOT` / `ACE-BASE` / `ACE-GAME`（进程 `SGuard64` / `SGuardSvc64`） | 腾讯 ACE 反作弊（腾讯系游戏）/ Tencent ACE anti-cheat (Tencent games) |
   | `vgk` / `vgc` | 无畏契约（Riot Vanguard）/ VALORANT (Riot Vanguard) |
   | `mhyprot2` / `HoYoKProtect` | 米哈游系游戏 / miHoYo / HoYoverse games |

3. **停止并禁用驱动 / Stop and disable the driver**：完全退出对应游戏平台（包括托盘图标和后台进程），然后用管理员命令行执行（以完美平台为例）/ Fully exit the corresponding game platform (including tray icons and background processes), then run in an administrator command prompt (using Perfect World Arena as an example)：
   ```bat
   sc.exe stop MessageTransfer
   sc.exe config MessageTransfer start= disabled
   ```
   然后**重启电脑**，再启动 VirtualBox / Then **restart the computer** and start VirtualBox again.
   之后想恢复游戏时，执行 `sc.exe config MessageTransfer start= auto` 并重启即可 / To restore the game later, run `sc.exe config MessageTransfer start= auto` and restart.
4. **如果没有发现反作弊驱动，或以上方法无效 / If no anti-cheat driver is found, or the above does not work**，依次尝试 / try the following in order：
   - **纯英文路径 / Pure-English path**：如果虚拟机路径（或 Windows 用户名）含中文/特殊字符，在 VirtualBox 的 **管理 → 全局设定 → 常规** 中把"默认虚拟电脑位置"改为纯英文路径（如 `D:\VBoxVMs`），将虚拟机文件夹移动过去后，通过 **管理 → 添加** 重新注册移动后的 `.vbox` 文件 / If the VM path (or your Windows username) contains Chinese/special characters, change the "Default Machine Folder" under **File → Preferences → General** to a pure-English path (e.g., `D:\VBoxVMs`), move the VM folder there, and re-register the moved `.vbox` file via **Machine → Add**.
   - **修复安装 / Repair installation**：以管理员身份重新运行 VirtualBox 安装包，选择"修复（Repair）"，完成后重启电脑 / Re-run the VirtualBox installer as administrator, choose "Repair", and restart the computer afterward.
   - **杀毒/安全软件 / Antivirus / security software**：检查 360、金山毒霸、火绒等安全软件是否拦截了 VirtualBox 进程，将 VirtualBox 安装目录加入白名单，或暂时退出安全软件后再试 / Check whether security software (e.g., 360, Kingsoft, Huorong) is blocking VirtualBox processes; add the VirtualBox installation directory to its whitelist, or temporarily exit the security software and try again.
   - 注册表 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\VBoxDrv`，将 `Start` 的值改为 `2`（自动），重启电脑 / In Registry `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\VBoxDrv`, change the value of `Start` to `2` (automatic), then restart the computer.
   - 管理员 CMD 执行 `bcdedit /set hypervisorlaunchtype off` 后重启；并检查 Windows 安全中心 → 设备安全性 → 内核隔离，关闭"内存完整性" / Run `bcdedit /set hypervisorlaunchtype off` in an administrator CMD and restart; also check Windows Security → Device security → Core isolation, and turn off "Memory integrity".

**参考 / References**：
- [GitHub - AntiCheatToggle：一键关闭游戏反作弊驱动，修复 VirtualBox 报 VERR_INVALID_NAME (-104)](https://github.com/lsxll666/AntiCheatToggle)
- [CSDN - 解决 VirtualBox 启动报错 -104，和 CS 完美平台冲突的终极方案](https://blog.csdn.net/2403_89734293/article/details/160900870)
- [吾爱破解 - VirtualBox 虚拟机打开报错（supR3HardenedWinReSpawn）](https://www.52pojie.cn/thread-1761453-1-1.html)
- [keepnight - VirtualBox 中 "Invalid (malformed) file/path name" 报错解决](https://www.keepnight.com/archives/2790/)

---

*祝你安装顺利，学习愉快！如有问题，请及时联系课程助教。*
*Wish you a smooth installation and happy learning! If you have any questions, please contact the course TA in time.*
