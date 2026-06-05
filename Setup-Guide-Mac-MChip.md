# EIE330 FPGA-BASED SYSTEM DESIGN — Mac (M 芯片) 用户环境安装指南 / User Environment Setup Guide for Mac (M Chip)

> 本指南面向使用 **Mac (Apple Silicon / M1/M2/M3/M4 芯片)** 的同学，讲解如何在 VirtualBox 上安装 **Ubuntu 24.04 ARM64 Server**，再配置图形化桌面环境，并安装课程所需的全部软件环境。
>
> This guide is for students using **Mac (Apple Silicon / M1/M2/M3/M4 chips)**. It explains how to install **Ubuntu 24.04 ARM64 Server** on VirtualBox, configure a graphical desktop environment, and install all software required for the course.
>
> 如果你使用的是 **Windows** 或 **Mac (Intel 芯片)**，请参考另一份文档：`Setup-Guide-Windows.md`。
>
> If you are using **Windows** or **Mac (Intel chip)**, please refer to the other document: `Setup-Guide-Windows.md`.
>
> ⚠️ **为什么 Mac M 芯片需要特殊处理？** / **Why does Mac M chip require special handling?**
> M 芯片基于 ARM 架构，与 Intel/AMD 的 x86 架构不同。因此需要安装 ARM64 版本的 Ubuntu，且 VirtualBox 在 Mac M 芯片上的支持有限，需安装 Server 版本后手动配置图形界面。
>
> The M chip is based on the ARM architecture, which is different from the x86 architecture of Intel/AMD. Therefore, you need to install the ARM64 version of Ubuntu, and VirtualBox's support for Mac M chips is limited, so you need to install the Server version and manually configure the graphical interface.

---

## 目录 / Table of Contents

1. [准备工作：需要下载的文件 / Prerequisites: Files to Download](#1-准备工作需要下载的文件--prerequisites-files-to-download)
2. [在 VirtualBox 上安装 Ubuntu Server / Install Ubuntu Server on VirtualBox](#2-在-virtualbox-上安装-ubuntu-server--install-ubuntu-server-on-virtualbox)
3. [安装图形化桌面环境 / Install Graphical Desktop Environment](#3-安装图形化桌面环境--install-graphical-desktop-environment)
4. [安装 Guest Additions 与设置共享文件夹 / Install Guest Additions and Set Up Shared Folders](#4-安装-guest-additions-与设置共享文件夹--install-guest-additions-and-set-up-shared-folders)
5. [安装 VS Code 与 GitHub Desktop / Install VS Code and GitHub Desktop](#5-安装-vs-code-与-github-desktop--install-vs-code-and-github-desktop)
6. [安装 Verilog-Quiz-System / Install Verilog-Quiz-System](#6-安装-verilog-quiz-system--install-verilog-quiz-system)
7. [安装 VGA Simulator / Install VGA Simulator](#7-安装-vga-simulator--install-vga-simulator)

---

## 1. 准备工作：需要下载的文件 / Prerequisites: Files to Download

在开始安装前，请先下载以下文件。建议创建一个专门的文件夹（如 `EIE330_Downloads`）存放它们。

Before starting the installation, please download the following files. It is recommended to create a dedicated folder (e.g., `EIE330_Downloads`) to store them.

| # | 文件名 / File Name | 用途 / Purpose | 下载地址 / Download Link |
|---|--------|------|----------|
| 1 | VirtualBox for Mac (Apple Silicon) | 虚拟机软件 / Virtual machine software | https://www.virtualbox.org/wiki/Downloads → **macOS / Apple Silicon hosts** |
| 2 | Ubuntu 24.04 ARM64 Server ISO | 操作系统镜像 (~2-3 GB) / OS image (~2-3 GB) | https://cdimage.ubuntu.com/releases/24.04.4/release/ → **64-bit ARM (ARMv8/AArch64) server install image** |
| 3 | VS Code (arm64 .deb) | 代码编辑器 / Code editor | https://code.visualstudio.com/download → `.deb` 选 `arm64` / select `arm64` for `.deb` |
| 4 | GitHub Desktop (arm64 .deb) | Git 图形化管理工具 / Git GUI tool | https://github.com/shiftkey/desktop/releases/tag/release-3.4.13-linux1 → `GitHubDesktop-linux-arm64-3.4.13-linux1.deb` |
| 5 | Verilog Quiz System (`verilog-quiz-linux-arm64.zip`) | 课程作业系统 / Course assignment system | https://github.com/pikipity/Verilog-Quiz-System/releases → `verilog-quiz-linux-arm64.zip` |
| 6 | VGA Simulator Launcher (`vga-launcher-linux-arm64.tar.gz`) | VGA 模拟器启动器 / VGA simulator launcher | https://github.com/pikipity/Simple-VGA-Simulator/releases → `vga-launcher-linux-arm64.tar.gz` |
| 7 | Example Projects (可选 / Optional) | 示例项目 / Example projects | https://github.com/pikipity/Simple-VGA-Simulator → Code → Download ZIP |

> 💡 **提示 / Tip**：如果你在中国内地，下载速度可能较慢。Ubuntu ISO 可以考虑使用清华镜像源：https://mirrors.tuna.tsinghua.edu.cn/ubuntu-cdimage/releases/24.04/release/
> If you are in mainland China, the download speed may be slow. Consider using the Tsinghua mirror for the Ubuntu ISO: https://mirrors.tuna.tsinghua.edu.cn/ubuntu-cdimage/releases/24.04/release/
> 进入页面后，请下载文件名类似 `ubuntu-24.04.x-live-server-arm64.iso` 的文件（`x` 为补丁版本号，下载最新的即可）。
> After entering the page, please download the file with a name similar to `ubuntu-24.04.x-live-server-arm64.iso` (`x` is the patch version number; download the latest one).

---

## 2. 在 VirtualBox 上安装 Ubuntu Server / Install Ubuntu Server on VirtualBox

### 2.1 安装 VirtualBox / Install VirtualBox

1. 双击下载的 `VirtualBox-7.x.x-macOSArm64.dmg`（Double-click the downloaded `VirtualBox-7.x.x-macOSArm64.dmg`）。
2. 按照提示将 VirtualBox 拖入 **Applications** 文件夹（Drag VirtualBox into the **Applications** folder as prompted）。
3. 首次打开时，macOS 可能会提示安全警告，前往 **系统设置 → 隐私与安全性**（System Settings → Privacy & Security）中允许打开。
4. 启动 VirtualBox（Launch VirtualBox）。

### 2.2 创建虚拟机 / Create a Virtual Machine

1. 打开 VirtualBox（Open VirtualBox），点击 **"New"**（蓝色新建按钮 / blue New button）。
2. 配置基本信息（Configure basic information）：

   | 项目 / Item | 建议填写 / Suggested Value |
   |------|----------|
   | Name | `Ubuntu-EIE330-ARM` |
   | Folder | 选择一个磁盘空间充足的文件夹（建议预留 100GB+）/ Choose a folder with sufficient disk space (100GB+ recommended) |
   | ISO Image | 点击下拉框 → **Other...** → 选择你下载的 `ubuntu-24.04.x-live-server-arm64.iso` / Click dropdown → **Other...** → Select your downloaded `ubuntu-24.04.x-live-server-arm64.iso` |
   | Type | Linux |
   | Version | Ubuntu (64-bit) |

3. 配置硬件（Hardware / Configure hardware）：

   | 项目 / Item | 建议值 / Suggested Value |
   |------|--------|
   | Base Memory | **4096 MB (4GB)** 或更多 / or more |
   | Processors | **2 核（cores）** 或更多 / or more |

4. 配置虚拟硬盘（Hard Disk / Configure virtual hard disk）：

   | 项目 / Item | 建议值 / Suggested Value |
   |------|--------|
   | Disk Size | **100.00 GB** |
   | Hard Disk File Type | VDI (VirtualBox Disk Image) |
   | Storage | **Dynamically allocated**（动态分配，节省实际占用空间 / dynamically allocated, saves actual disk space） |

5. 点击 **Finish**（点击 Finish / Click Finish），虚拟机创建完成（Virtual machine creation completed）。

### 2.3 安装 Ubuntu Server 系统 / Install Ubuntu Server System

Server 版本没有图形界面，安装过程是基于文本的，请仔细阅读每一步。

The Server version has no graphical interface, and the installation process is text-based. Please read each step carefully.

1. 选中虚拟机（Select the VM），点击 **"Start"** 启动（to start）。
2. 在启动菜单中选择 **"Try or Install Ubuntu Server"**（Select "Try or Install Ubuntu Server" from the boot menu），按回车（press Enter）。
3. **语言选择（Language selection）**：选择你熟悉的语言（如 **English** 或 **中文** / Choose your preferred language, e.g., **English** or **Chinese**），按回车（press Enter）。
4. **键盘布局（Keyboard layout）**：通常保持默认即可（Usually keep the default），按 **Done** 继续（press Done to continue）。
5. **安装类型（Installation type）**：选择 **"Ubuntu Server"**（不是 minimized 版本 / not the minimized version），按 **Done** 继续。
6. **网络配置（Network configuration）**：VirtualBox 默认使用 NAT（uses NAT by default），通常会自动获取 IP（usually obtains IP automatically），直接按 **Done** 继续。
7. **代理配置（Proxy configuration）**：如果没有特殊需求（If no special requirements），直接按 **Done** 跳过（press Done to skip）。
8. **镜像源配置（Mirror configuration）**：
   - 默认使用 Ubuntu 官方源即可（Use the official Ubuntu source by default），澳门同学无需修改（Macau students do not need to change）。
   - 如果你在中国内地（If you are in mainland China），官方源可能较慢（the official source may be slow），可以替换为清华镜像源（can replace with Tsinghua mirror）：
     - 输入（Enter）：`https://mirrors.tuna.tsinghua.edu.cn/ubuntu`
   - 按 **Done** 继续。
9. **磁盘分区（Disk partitioning）**：
   - 选择 **"Use an entire disk"**（使用整个磁盘 / Use an entire disk）
   - 确认磁盘是虚拟磁盘（Confirm the disk is a virtual disk），如 `VBOX_HARDDISK`
   - 选择 **"Done"** → **"Continue"** 确认（to confirm）
   - ⚠️ **不用担心！这只影响虚拟磁盘，完全不会影响你的 macOS 系统！** / **Don't worry! This only affects the virtual disk and will not affect your macOS system at all!**
10. **用户配置（User configuration）**：

    | 项目 / Item | 建议填写 / Suggested Value |
    |------|----------|
    | Your name | 你的名字 / Your name |
    | Your server's name | `ubuntu-eie330` |
    | Username | `student` |
    | Password | 设置一个你能记住的密码 / Set a password you can remember |
    | Confirm password | 重复输入密码 / Repeat the password |

11. **SSH 配置（SSH configuration）**：
    - ✅ 勾选 **"Install OpenSSH server"**（安装 SSH 服务 / Install SSH service）
    - 这样你可以通过 macOS 终端远程连接虚拟机（This allows you to remotely connect to the VM via the macOS terminal），方便后续操作（convenient for subsequent operations）
    - 按 **Done** 继续。
12. **Featured Server Snaps**：不需要选择任何 snap（No need to select any snaps），直接按 **Done** 继续。
13. 等待安装完成（约 10-20 分钟）（Wait for installation to complete, about 10-20 minutes）。
14. 安装完成后（After installation is complete），选择 **"Reboot Now"**（立即重启 / Reboot now）。
15. 重启时可能会提示移除安装介质（`Please remove the installation medium, then press ENTER`）（You may be prompted to remove the installation medium）：
    - 在 VirtualBox 菜单栏点击 `Devices → Optical Drives`（In the VirtualBox menu bar, click `Devices → Optical Drives`），检查菜单中是否显示 `Remove disk from virtual drive`（Check if `Remove disk from virtual drive` is shown）：
      - 如果有（If yes），说明 ISO 尚未移除（the ISO has not been removed yet），点击它移除安装介质（click it to remove the installation medium）。
      - 如果显示的是 `Insert disk...` 或呈灰色（If it shows `Insert disk...` or is grayed out），说明 ISO 已经自动移除（the ISO has been automatically removed）。
    - 确认安装介质已移除后（After confirming the installation medium is removed），回到虚拟机窗口按回车继续重启（return to the VM window and press Enter to continue rebooting）。

---

## 3. 安装图形化桌面环境 / Install Graphical Desktop Environment

Ubuntu Server 默认没有图形界面，我们需要手动安装桌面环境。

Ubuntu Server does not have a graphical interface by default; we need to manually install a desktop environment.

### 3.1 登录系统 / Log In to the System

重启后，你会看到一个纯文本的登录界面：

After rebooting, you will see a plain text login interface:

1. 输入你的用户名（如 `student`）（Enter your username, e.g., `student`），按回车（press Enter）。
2. 输入密码（输入时不显示任何字符，这是正常的）（Enter your password; no characters will be displayed during input, which is normal），按回车（press Enter）。
3. 成功登录后，会显示命令提示符（After successful login, the command prompt will be displayed）。

### 3.2 更新系统并安装桌面环境 / Update System and Install Desktop Environment

依次运行以下命令：

Run the following commands in sequence:

```bash
# 1. 更新软件包列表 / Update package list
sudo apt update

# 2. 安装 Ubuntu 桌面环境（完整版，包含常用软件）/ Install Ubuntu desktop environment (full version, includes common software)
# 这个过程需要较长时间（约 20-40 分钟），请耐心等待 / This process takes a long time (about 20-40 minutes), please be patient
sudo apt install -y ubuntu-desktop

# 3. 禁用网络等待服务，避免虚拟机启动时因等待网络而卡顿 / Disable network wait service to avoid VM startup delays due to waiting for network
sudo systemctl disable --now systemd-networkd-wait-online.service
sudo systemctl mask systemd-networkd-wait-online.service
sudo systemctl disable --now systemd-networkd.service
sudo systemctl mask systemd-networkd.service

# 4. 安装完成后，重启系统 / After installation is complete, reboot the system
sudo reboot
```

> 💡 **安装说明 / Installation Notes**：
> - `ubuntu-desktop` 会安装 GNOME 桌面环境、Firefox 浏览器、LibreOffice 等常用软件。/ `ubuntu-desktop` will install the GNOME desktop environment, Firefox browser, LibreOffice, and other common software.
> - 如果磁盘空间有限，可以安装精简版桌面（If disk space is limited, you can install the minimal desktop）：`sudo apt install -y ubuntu-desktop-minimal`
> - 安装过程中会提示选择显示管理器（Display Manager）（During installation, you will be prompted to select a Display Manager），选择 **gdm3**，按回车确认（select **gdm3**, press Enter to confirm）。

### 3.3 进入图形界面 / Enter the Graphical Interface

重启后，系统会自动进入图形登录界面：

After rebooting, the system will automatically enter the graphical login interface:

1. 点击你的用户名（Click your username）。
2. 输入密码，按回车登录（Enter password, press Enter to log in）。
3. 首次进入桌面可能需要一些初始化时间，请耐心等待（The first time entering the desktop may require some initialization time, please be patient）。

> ✅ 现在你已经拥有了一个带有图形界面的 Ubuntu 24.04 ARM64 系统！
>
> ✅ You now have an Ubuntu 24.04 ARM64 system with a graphical interface!

---

## 4. 安装 Guest Additions 与设置共享文件夹 / Install Guest Additions and Set Up Shared Folders

### 4.1 安装 Guest Additions / Install Guest Additions

Guest Additions 是 VirtualBox 的增强工具包，安装后可以：

Guest Additions is VirtualBox's enhancement package. After installation, it can:

- 让虚拟机支持全屏显示和自动调整分辨率（Enable full-screen display and automatic resolution adjustment for the VM）
- 实现主机和虚拟机之间的剪贴板共享（Enable clipboard sharing between the host and the VM）
- 启用共享文件夹功能（Enable shared folder functionality）

**安装步骤 / Installation Steps：**

1. 启动 Ubuntu 虚拟机，登录进入桌面（Start the Ubuntu VM and log in to the desktop）。
2. 打开终端（`Ctrl + Alt + T`）（Open the terminal）。
3. 先安装编译 Guest Additions 所需的依赖（First, install the dependencies required to compile Guest Additions）：
   ```bash
   sudo apt update
   sudo apt install -y build-essential dkms linux-headers-$(uname -r)
   ```
4. 在 VirtualBox 菜单栏点击（In the VirtualBox menu bar, click）：
   ```
   Devices → Insert Guest Additions CD Image...
   ```
   （设备 → 插入 Guest Additions CD 镜像... / Device → Insert Guest Additions CD Image...）
5. Ubuntu 可能会自动弹出一个光盘图标窗口（Ubuntu may automatically pop up a CD icon window），如果没有（if not），点击文件管理器左侧的光盘图标（click the CD icon on the left side of the file manager）。
6. 在光盘窗口中（In the CD window），**右键点击空白处** → **"Open in Terminal"**（在终端中打开 / Open in Terminal）。
7. 在终端中运行安装脚本（ARM64 架构请使用带 `-arm64` 后缀的文件）（Run the installation script in the terminal; for ARM64 architecture, use the file with the `-arm64` suffix）：
   ```bash
   sudo ./VBoxLinuxAdditions-arm64.run
   ```
8. 输入密码，等待安装完成（Enter password, wait for installation to complete）。
9. 重启虚拟机使增强功能生效（Reboot the VM to make the enhancements take effect）：
   ```bash
   sudo reboot
   ```

### 4.2 设置共享文件夹 / Set Up Shared Folders

共享文件夹让你可以方便地在 macOS 和 Ubuntu 之间传输文件。

Shared folders allow you to conveniently transfer files between macOS and Ubuntu.

**步骤 / Steps：**

1. **在 macOS 上创建一个文件夹** 作为共享文件夹，例如 `~/SharedVM`（Create a folder on macOS as the shared folder, e.g., `~/SharedVM`）。
2. **关闭 Ubuntu 虚拟机**（完全关闭，不是挂起）（Shut down the Ubuntu VM completely, not suspend）。
3. 在 VirtualBox 主界面（In the VirtualBox main interface），选中虚拟机（select the VM），点击 **"Settings"**（设置 / Settings）。
4. 选择左侧的 **"Shared Folders"**（共享文件夹 / Shared Folders）→ 点击右侧的 **"+"** 按钮（click the "+" button on the right）。
5. 配置共享文件夹（Configure shared folder）：
   - **Folder Path**: 点击下拉箭头 → **Other...** → 选择刚才创建的 `~/SharedVM`（Click dropdown → **Other...** → Select the `~/SharedVM` you just created）
   - **Folder Name**: 填写 `shared`（Enter `shared`）
   - ✅ 勾选 **Auto-mount**（自动挂载 / Auto-mount）
   - ✅ 勾选 **Make Permanent**（永久生效 / Make Permanent）
6. 点击 **OK** 保存设置，启动虚拟机（Click **OK** to save settings, start the VM）。
7. 在 Ubuntu 终端中运行以下命令（将当前用户加入 `vboxsf` 组）（Run the following command in the Ubuntu terminal to add the current user to the `vboxsf` group）：
   ```bash
   sudo usermod -aG vboxsf $USER
   ```
8. **重启虚拟机**（Reboot the VM）：
   ```bash
   sudo reboot
   ```
9. 重启后，共享文件夹会自动挂载到 `/media/sf_shared`（After rebooting, the shared folder will be automatically mounted to `/media/sf_shared`）。

> ✅ 现在你可以在 Ubuntu 的 `/media/sf_shared` 文件夹和 macOS 的 `~/SharedVM` 文件夹之间自由传输文件了！
>
> ✅ You can now freely transfer files between Ubuntu's `/media/sf_shared` folder and macOS's `~/SharedVM` folder!

---

## 5. 安装 VS Code 与 GitHub Desktop / Install VS Code and GitHub Desktop

### 5.1 安装 VS Code / Install VS Code

VS Code 是课程推荐的代码编辑器，支持 Verilog 语法高亮和插件扩展。

VS Code is the recommended code editor for this course, supporting Verilog syntax highlighting and plugin extensions.

**安装步骤 / Installation Steps：**

1. 将你下载的 VS Code `.deb` 安装包（文件名类似 `code_xxx_arm64.deb`）复制到 Ubuntu 中（可以通过共享文件夹或直接拖放）（Copy the downloaded VS Code `.deb` package (file name similar to `code_xxx_arm64.deb`) to Ubuntu (via shared folder or direct drag-and-drop)）。
2. 在 Ubuntu 中打开终端（`Ctrl + Alt + T`）（Open the terminal in Ubuntu）。
3. 进入存放安装包的目录（假设在 Downloads）（Navigate to the directory where the package is stored (assuming in Downloads)）：
   ```bash
   cd ~/Downloads
   ```
4. 安装 VS Code（Install VS Code）：
   ```bash
   sudo apt install ./code_*_arm64.deb -y
   ```
5. 安装完成后，你可以在应用菜单中搜索 "Visual Studio Code" 打开（After installation, you can search for "Visual Studio Code" in the application menu to open it）。

### 5.2 安装 GitHub Desktop / Install GitHub Desktop

GitHub Desktop 提供图形化界面管理 Git 仓库，对于不熟悉命令行的同学非常友好。

GitHub Desktop provides a graphical interface for managing Git repositories, which is very friendly for students unfamiliar with the command line.

**安装步骤 / Installation Steps：**

1. 将你下载的 GitHub Desktop `.deb` 安装包（`GitHubDesktop-linux-arm64-3.4.13-linux1.deb`）复制到 Ubuntu 中（可以通过共享文件夹或直接拖放）（Copy the downloaded GitHub Desktop `.deb` package (`GitHubDesktop-linux-arm64-3.4.13-linux1.deb`) to Ubuntu）。
2. 在 Ubuntu 中打开终端（`Ctrl + Alt + T`）（Open the terminal in Ubuntu）。
3. 进入存放安装包的目录（假设在 Downloads）（Navigate to the directory where the package is stored）：
   ```bash
   cd ~/Downloads
   ```
4. 安装 GitHub Desktop（Install GitHub Desktop）：
   ```bash
   sudo apt install ./GitHubDesktop-linux-arm64-3.4.13-linux1.deb -y
   ```
5. 如果在安装过程中提示缺少依赖（If dependency errors occur during installation），运行以下命令修复（run the following command to fix）：
   ```bash
   sudo apt --fix-broken install -y
   ```
6. 安装完成后，在应用菜单中搜索 "GitHub Desktop" 打开（After installation, search for "GitHub Desktop" in the application menu to open it）。

> 💡 **首次使用 GitHub Desktop / First time using GitHub Desktop**：你需要登录你的 GitHub 账号。如果没有账号，请先在 https://github.com 注册。
>
> You need to log in to your GitHub account. If you don't have an account, please register at https://github.com first.

---

## 6. 安装 Verilog-Quiz-System / Install Verilog-Quiz-System

Verilog Quiz System 是课程的作业/考试系统，用于完成每周的 Verilog 编程练习。

Verilog Quiz System is the course's assignment/exam system, used to complete weekly Verilog programming exercises.

### 6.1 安装前置依赖 / Install Prerequisites

在使用 Verilog Quiz System 之前，需要安装两个软件：

Before using Verilog Quiz System, you need to install two software packages:

**1. 安装 Icarus Verilog（Verilog 仿真器）/ Install Icarus Verilog (Verilog Simulator)**

```bash
sudo apt-get update
sudo apt-get install -y iverilog
```

**2. 安装 GTKWave（波形查看器）/ Install GTKWave (Waveform Viewer)**

```bash
sudo apt-get install -y gtkwave
```

**验证安装 / Verify Installation：**

```bash
# 验证 iverilog / Verify iverilog
iverilog -v
# 预期输出类似：Icarus Verilog version 12.0 (stable) / Expected output similar to: Icarus Verilog version 12.0 (stable)

# 验证 GTKWave / Verify GTKWave
gtkwave --version
# 预期输出类似：GTKWave Analyzer version XXX / Expected output similar to: GTKWave Analyzer version XXX
```

### 6.2 安装 Verilog-Quiz-System / Install Verilog-Quiz-System

1. 将你下载的 `verilog-quiz-linux-arm64.zip` 复制到 Ubuntu（如放到 `~/Downloads`）（Copy the downloaded `verilog-quiz-linux-arm64.zip` to Ubuntu (e.g., to `~/Downloads`)）。
2. 打开终端，解压文件（Open terminal, extract the file）：
   ```bash
   cd ~/Downloads
   unzip verilog-quiz-linux-arm64.zip
   ```
3. 进入解压后的目录，运行安装脚本（Navigate to the extracted directory, run the installation script）：
   ```bash
   cd verilog-quiz-linux-arm64
   ./install.sh
   ```
4. 安装完成后，在应用菜单中搜索 "Verilog Quiz System" 即可找到并启动程序（After installation, search for "Verilog Quiz System" in the application menu to find and launch the program）。

> 📖 使用教程请参考 / For usage instructions, please refer to：[Verilog-Quiz-System 官方手册 / Verilog-Quiz-System Official Manual](https://github.com/pikipity/Verilog-Quiz-System/blob/main/Manual%20for%20EIE330%20Students.md)

---

## 7. 安装 VGA Simulator / Install VGA Simulator

VGA Simulator 是本课程的重要工具，用于在电脑上模拟 FPGA 开发板的 VGA 显示效果，无需购买实体开发板。

VGA Simulator is an important tool for this course, used to simulate the VGA display effect of an FPGA development board on your computer without needing to purchase a physical board.

### 7.1 安装前置依赖 / Install Prerequisites

VGA Simulator 基于 Verilator + SDL2 构建，需要安装以下软件包：

VGA Simulator is built on Verilator + SDL2 and requires the following packages:

```bash
# 1. 更新软件包列表 / Update package list
sudo apt-get update

# 2. 安装编译工具 / Install build tools
sudo apt-get install -y build-essential

# 3. 安装 Verilator（Verilog 仿真器）/ Install Verilator (Verilog simulator)
sudo apt-get install -y verilator

# 4. 安装 SDL2（图形库）/ Install SDL2 (graphics library)
sudo apt-get install -y libsdl2-dev

# 5. 安装 git（版本控制工具，推荐）/ Install git (version control tool, recommended)
sudo apt-get install -y git
```

> 💡 安装过程可能需要 5-10 分钟，取决于网络速度。如果提示 "Do you want to continue? [Y/n]"，输入 `Y` 然后回车。
>
> The installation process may take 5-10 minutes, depending on network speed. If prompted "Do you want to continue? [Y/n]", type `Y` and press Enter.

**如果安装 `libsdl2-dev` 遇到版本错误 / If you encounter version errors when installing `libsdl2-dev`：**

```bash
# 添加 Ubuntu 官方更新源 / Add Ubuntu official update sources
sudo tee -a /etc/apt/sources.list << 'EOF'
deb http://archive.ubuntu.com/ubuntu noble-updates main universe
deb http://security.ubuntu.com/ubuntu noble-security main universe
EOF

# 更新并重新安装 / Update and reinstall
sudo apt update
sudo apt install -y libsdl2-dev
```

### 7.2 验证安装 / Verify Installation

安装完成后，验证所有工具是否正确安装：

After installation, verify that all tools are installed correctly:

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

### 7.3 安装 VGA Simulator / Install VGA Simulator

1. 将你下载的 `vga-launcher-linux-arm64.tar.gz` 复制到 Ubuntu（如放到 `~/Downloads`）（Copy the downloaded `vga-launcher-linux-arm64.tar.gz` to Ubuntu）。
2. 打开终端，解压文件（Open terminal, extract the file）：
   ```bash
   cd ~/Downloads
   tar -xzf vga-launcher-linux-arm64.tar.gz
   ```
3. 进入解压后的目录，运行安装脚本（Navigate to the extracted directory, run the installation script）：
   ```bash
   cd vga-launcher-linux-arm64
   ./install.sh
   ```
4. 安装完成后，在应用菜单中搜索 "Simple VGA Simulator" 即可找到并启动程序（After installation, search for "Simple VGA Simulator" in the application menu to find and launch the program）。

> 📖 使用教程请参考 / For usage instructions, please refer to：[Simple-VGA-Simulator 官方手册 / Simple-VGA-Simulator Official Manual](https://github.com/pikipity/Simple-VGA-Simulator/blob/main/Manual%20for%20EIE330%20Students.md)

---

## 故障排除 / Troubleshooting

### Q1: VirtualBox 在 Mac M 芯片上无法启动 / 报错 / VirtualBox fails to start / reports errors on Mac M chip

**原因 / Cause**：VirtualBox 对 Apple Silicon 的支持仍在完善中，需要确保版本正确。/ VirtualBox's support for Apple Silicon is still being improved; you need to ensure the correct version.

**解决 / Solution**：
1. 确认下载的是 **Apple Silicon** 版本，不是 Intel 版本。/ Confirm that you downloaded the **Apple Silicon** version, not the Intel version.
2. 确保 macOS 版本较新（建议 macOS 13 Ventura 或更高）。/ Ensure your macOS version is relatively new (macOS 13 Ventura or higher recommended).
3. 如果遇到权限问题，前往 **系统设置 → 隐私与安全性** 中允许 VirtualBox 内核扩展。/ If you encounter permission issues, go to **System Settings → Privacy & Security** to allow VirtualBox kernel extensions.
4. 如 VirtualBox 无法正常工作，可考虑使用 [UTM](https://mac.getutm.app/) 作为替代虚拟机软件。/ If VirtualBox does not work properly, consider using [UTM](https://mac.getutm.app/) as an alternative virtual machine software.

### Q2: 安装 `ubuntu-desktop` 后重启还是进入文本界面 / Rebooting after installing `ubuntu-desktop` still enters text interface

**解决 / Solution**：
```bash
# 检查显示管理器是否安装 / Check if display manager is installed
sudo systemctl status gdm3

# 如果 gdm3 没有运行，手动启动并启用 / If gdm3 is not running, start and enable it manually
sudo systemctl start gdm3
sudo systemctl enable gdm3

# 设置默认启动到图形界面 / Set default boot to graphical interface
sudo systemctl set-default graphical.target

# 重启 / Reboot
sudo reboot
```

### Q3: 共享文件夹提示权限不足 / Shared folder shows insufficient permissions

**解决 / Solution**：
```bash
# 确认当前用户已在 vboxsf 组 / Confirm current user is in vboxsf group
sudo usermod -aG vboxsf $USER

# 必须完全重启虚拟机（不是注销）/ Must fully reboot the VM (not just log out)
sudo reboot
```

### Q4: 安装 `.deb` 包时提示缺少依赖 / Installing `.deb` package shows missing dependencies

**解决 / Solution**：
```bash
sudo apt --fix-broken install -y
```

### Q5: Ubuntu Server 安装过程中网络连接失败 / Network connection fails during Ubuntu Server installation

**解决 / Solution**：
1. 在 VirtualBox 设置中，确认网络适配器已启用，类型为 **NAT**。/ In VirtualBox settings, confirm the network adapter is enabled and set to **NAT**.
2. 如果 NAT 无法工作，尝试切换到 **桥接网卡 (Bridged Adapter)**。/ If NAT does not work, try switching to **Bridged Adapter**.
3. 确保 Mac 主机的网络连接正常。/ Ensure the Mac host's network connection is normal.

### Q6: Guest Additions 安装失败 / Guest Additions installation fails

**解决 / Solution**：
```bash
# 确保已安装必要的编译依赖 / Ensure necessary compilation dependencies are installed
sudo apt update
sudo apt install -y build-essential dkms linux-headers-$(uname -r)

# 重新挂载 Guest Additions ISO 并安装 / Remount Guest Additions ISO and install
# Devices → Insert Guest Additions CD Image...
cd /media/$USER/VBox_GAs_*/
sudo ./VBoxLinuxAdditions-arm64.run
```

---

*祝你安装顺利，学习愉快！如有问题，请及时联系课程助教。*

*Wishing you a smooth installation and enjoyable learning! If you have any questions, please contact the course TA promptly.*
