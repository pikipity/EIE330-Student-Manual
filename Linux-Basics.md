# EIE330 FPGA-BASED SYSTEM DESIGN 的 Linux 基础 / Linux Basics for EIE330 FPGA-BASED SYSTEM DESIGN

> 本指南涵盖本课程所需的最低 Linux 命令行知识。  
> This guide covers the minimum Linux command-line knowledge required for this course.

---

## 1. 什么是终端？ / What Is a Terminal?

**终端（Terminal）** 是一个允许你通过输入命令来控制计算机的程序。虽然你可能习惯于在 Windows 上通过图形界面点击操作，但在 Linux 中，许多操作通过命令输入更为高效。

A **terminal** is a program that allows you to control your computer by typing commands. While you may be used to clicking through graphical interfaces on Windows, many operations are more efficient through command input in Linux.

---

## 2. 如何打开终端 / How to Open a Terminal

| 方法 / Method | 步骤 / Steps |
|--------|-------|
| **键盘快捷键 / Keyboard Shortcut** | 按 `Ctrl` + `Alt` + `T`（Press `Ctrl` + `Alt` + `T`） |
| **应用程序菜单 / Applications Menu** | 点击左下角的网格图标（"Show Applications"），然后搜索 **terminal**（Click the grid icon ("Show Applications") in the bottom-left corner, then search for **terminal**） |
| **右键菜单 / Right-click Menu** | 在桌面空白区域或文件管理器窗口内右键单击，然后选择 **"Open in Terminal"**（Right-click on an empty area of the desktop or inside a file manager window, then select **"Open in Terminal"**） |

---

## 3. 基础命令 / Basic Commands

### 理解命令提示符 / Understanding the Prompt

当你打开终端时，你会看到一个类似如下的提示符：

When you open a terminal, you will see a prompt similar to:

```
username@computer-name:~$
```

- `username` — 你的用户名 / your user name
- `computer-name` — 计算机的主机名 / the computer's host name
- `~` — 当前目录（`~` 表示你的 **home** 目录）/ the current directory (`~` means your **home** directory)
- `$` — 表示普通用户权限（`#` 表示管理员 / root 权限）/ indicates normal user privileges (`#` means administrator / root privileges)

### 常用命令 / Essential Commands

| 命令 / Command | 全称 / Full Name | 功能 / Function | 示例 / Example |
|---------|-----------|----------|---------|
| `pwd` | Print Working Directory | 显示当前路径 / Show the current path | `pwd` |
| `ls` | List | 列出当前目录中的文件 / List files in the current directory | `ls`, `ls -la` |
| `cd` | Change Directory | 切换到另一个目录 / Move to another directory | `cd Documents`, `cd ..` |
| `mkdir` | Make Directory | 创建一个新文件夹 / Create a new folder | `mkdir my_project` |
| `cp` | Copy | 复制文件或文件夹 / Copy a file or folder | `cp file.txt backup.txt` |
| `mv` | Move | 移动或重命名文件 / Move or rename a file | `mv old.txt new.txt` |
| `rm` | Remove | 删除文件或文件夹 / Delete a file or folder | `rm file.txt`, `rm -r folder/` |
| `cat` | Concatenate | 显示文件内容 / Display file contents | `cat README.md` |
| `chmod` | Change Mode | 更改文件权限 / Change file permissions | `chmod +x script.sh` |
| `sudo` | Superuser Do | 以管理员权限执行命令 / Execute a command with admin privileges | `sudo apt update` |

### 详细示例 / Detailed Examples

```bash
# pwd — 查看当前位置 / see where you are
$ pwd
/home/username/Documents

# ls — 列出文件 / list files
$ ls                    # 简单列表 / simple list
$ ls -l                 # 详细列表，显示权限和大小 / detailed list with permissions and size
$ ls -a                 # 显示隐藏文件 / show hidden files
$ ls -la                # 详细列表 + 隐藏文件 / detailed + hidden files

# cd — 切换目录 / change directory
$ cd Documents          # 进入 Documents 文件夹 / enter the Documents folder
$ cd ..                 # 返回上级目录 / go to the parent directory
$ cd ~                  # 返回你的主目录 / go to your home directory
$ cd /                  # 返回根目录 / go to the root directory
$ cd -                  # 返回上一个目录 / go back to the previous directory

# mkdir — 创建文件夹 / create folders
$ mkdir MyProject
$ mkdir -p a/b/c        # 创建嵌套文件夹 / create nested folders

# cp — 复制 / copy
$ cp file.txt backup.txt         # 复制文件 / copy a file
$ cp -r folder1 folder2          # 复制整个文件夹（-r = 递归）/ copy an entire folder (-r = recursive)

# mv — 移动或重命名 / move or rename
$ mv old_name.txt new_name.txt   # 重命名 / rename
$ mv file.txt /home/user/Desktop/ # 移动到另一个位置 / move to another location

# rm — 删除（删除的文件无法恢复！）/ remove (deleted files cannot be recovered!)
$ rm file.txt                     # 删除文件 / delete a file
$ rm -r folder/                   # 删除文件夹 / delete a folder
$ rm -rf folder/                  # 强制删除（请极度谨慎使用）/ force delete (use with extreme caution)
```

> **提示 / Tip：** 按 `Tab` 键自动补全文件和文件夹名称（Press the `Tab` key to auto-complete file and folder names）。

---

## 4. 文件权限基础 / File Permission Basics

Linux 中的每个文件都有权限设置，决定了谁可以读取、写入或执行该文件。

Every file in Linux has permission settings that determine who can read, write, or execute it.

### 查看权限 / Viewing Permissions

```bash
$ ls -l run_simulation.sh
-rw-r--r-- 1 user user 1064 Jan 15 10:30 run_simulation.sh
#  ^^^^^^^^
#  权限部分 / permission section
```

- **第 1 个字符**：文件类型（`-` = 文件，`d` = 目录）/ **1st character**: file type (`-` = file, `d` = directory)
- **第 2–4 个字符**：所有者权限（`rwx` = 读 / 写 / 执行）/ **2nd–4th**: owner permissions (`rwx` = read / write / execute)
- **第 5–7 个字符**：组权限 / **5th–7th**: group permissions
- **第 8–10 个字符**：其他用户权限 / **8th–10th**: permissions for other users

### 修改权限 / Changing Permissions

```bash
# 添加执行权限，使脚本可以运行 / Add execute permission so a script can be run
$ chmod +x run_simulation.sh
```

执行 `chmod +x` 后，权限字符串变为 `-rwxr-xr-x`。`x` 表示该文件是可执行的。

After `chmod +x`, the permission string becomes `-rwxr-xr-x`. The `x` means the file is executable.

---

## 5. Linux 路径 / Linux Paths

在 Linux 中有两种表示路径的方式：

There are two ways to represent a path in Linux:

### 绝对路径 / Absolute Path

绝对路径是从根目录 `/` 开始的完整路径。无论你在何处，绝对路径始终指向同一位置。

A complete path starting from the root directory `/`. No matter where you are, an absolute path always points to the same location.

```
/home/username/Documents/project/file.txt
/etc/apt/sources.list
/usr/bin/verilator
```

### 相对路径 / Relative Path

相对路径是相对于当前目录的路径。目标位置会随着你当前位置的变化而变化。

A path relative to the current directory. The destination changes as your current location changes.

```
documents/file.txt       # 当前目录下的 "documents" 文件夹 / "documents" folder inside the current directory
../config/settings.txt   # 上级目录中的 "config" 文件夹 / "config" folder in the parent directory
./script.sh              # 当前目录中的 "script.sh" / "script.sh" in the current directory
```

### 特殊路径符号 / Special Path Symbols

| 符号 / Symbol | 含义 / Meaning | 示例 / Example |
|--------|---------|---------|
| `/` | 根目录 / Root directory | `cd /` |
| `~` | 用户主目录 / User home directory | `cd ~`, `~/Documents` |
| `.` | 当前目录 / Current directory | `./run.sh` |
| `..` | 上级目录 / Parent directory | `cd ..`, `../RTL` |

### 实际示例 / Practical Examples

假设你当前的位置为：

Assume your current location is:

```bash
$ pwd
/home/student/Projects/MyVGA/sim
```

| 目标 / Goal | 命令 / Command |
|------|---------|
| 使用绝对路径前往 RTL 文件夹 / Go to the RTL folder using absolute path | `cd /home/student/Projects/MyVGA/RTL` |
| 使用相对路径前往 RTL 文件夹 / Go to the RTL folder using relative path | `cd ../RTL` |
| 前往 Downloads 文件夹 / Go to the Downloads folder | `cd ~/Downloads` or `cd /home/student/Downloads` |
| 快速返回项目目录 / Return to the project quickly | `cd ~/Projects/MyVGA/sim` |

### 路径使用技巧 / Path Usage Tips

1. **在脚本中使用绝对路径** — 确保无论脚本在何处运行，都能找到文件。  
   **Use absolute paths in scripts** — ensures files can be found regardless of where the script runs.
2. **在日常操作中使用相对路径** — 更短且更方便。  
   **Use relative paths for daily operations** — shorter and more convenient.
3. **使用 `Tab` 补全以避免错误** — 输入文件或文件夹名称的前几个字母，然后按 `Tab`。  
   **Use `Tab` completion to avoid errors** — type the first few letters of a file or folder name, then press `Tab`.

---

学习愉快！/ *Happy learning!*
