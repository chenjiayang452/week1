# Week1 实验报告

> 文件名：`team_姓名_week1_draft.md`（周五提交）／`team_姓名_week1_final.md`（周天提交）

| 项目 | 内容 |
| --- | --- |
| 姓名 / 学号 | 陈家阳 / 2024xxxxxx |
| 班级 | |
| 实验日期 | 2026-12-02 |
| 实验环境 | Windows 11（宿主）+ VirtualBox 7.2.22 + Ubuntu 20.04.6 LTS（4GB 内存 / 2 核 / NAT 网络） |
| 工具链 | VSCode 1.148.0 + C/C++ 扩展 + gcc/g++ 9.4.0，Git 2.25.1 |
| 代码仓库 | https://github.com/chenjiayang452/week1 |

---

## 1. 实验任务

1. **Linux 环境搭建**：安装 Ubuntu 20.04 LTS，完成 UEFI/启动配置，掌握系统安装与基础配置（换源、常用工具）。
2. **VSCode 开发环境**：安装 VSCode 及 C/C++ 扩展，配置编译器，成功编译运行 Hello World。
3. **Git 版本管理**：掌握 `init / add / commit / push` 基本操作，将代码推送到远程仓库。
4. **Markdown 报告**：使用 Markdown 编写实验报告，包含标题、列表、代码块、图片等元素。

---

## 2. 实现过程（含主要步骤与截图）

### 2.1 创建虚拟机

在 VirtualBox 7.2.22 中新建虚拟机，配置如下：

| 项目 | 配置 |
| --- | --- |
| 名称 | chen |
| 类型 | Ubuntu (64-bit) |
| 内存 | 4096 MB |
| 处理器 | 2 核 |
| 虚拟硬盘 | 25 GB（VDI，动态分配） |
| 网络 | NAT（默认可访问外网） |

挂载 `ubuntu-20.04.6-desktop-amd64.iso`（4.05 GB）后启动安装程序。

> ⚠️ 说明：受本机磁盘空间与引导方式限制，本次采用**虚拟机**而非物理双系统方式部署 Ubuntu。虚拟化方式同样能完整验证 Linux 环境搭建、开发调试与 Git 操作的全过程。

![创建虚拟机](images/01-vm-create.png)

### 2.2 安装 Ubuntu 20.04

安装过程中选择"最小安装"，语言中文，时区 `Shanghai`，创建用户 `chen`。安装完成后重启进入桌面。

![Ubuntu 桌面](images/02-ubuntu-desktop.png)

### 2.3 安装 VirtualBox 增强功能

增强功能提供剪贴板共享、拖放文件、共享文件夹、分辨率自适应等能力，是宿主机与虚拟机协作的基础。

```bash
sudo apt update
sudo apt install -y build-essential dkms linux-headers-$(uname -r)
cd /media/chen/VBox_GAs_7.2.22
sudo ./VBoxLinuxAdditions.run
sudo reboot
```

安装完成后验证模块加载：

```bash
lsmod | grep -E 'vboxguest|vboxsf'
```

![增强功能安装成功](images/03-guest-additions.png)

### 2.4 安装 VSCode 与 C/C++ 扩展

从官网下载 `.deb` 包安装：

```bash
sudo apt install -y ./code_1.148.0-1795526052_amd64.deb
code --version
```

随后在扩展市场安装 Microsoft 官方 **C/C++** 扩展（`ms-vscode.cpptools`），并指定默认编译器为 `/usr/bin/g++`。

![C/C++ 扩展配置](images/04-vscode-cpp.png)

### 2.5 编写并运行 Hello World

新建工作目录与源文件：

```bash
mkdir -p ~/week1
cd ~/week1
code hello.cpp
```

`hello.cpp` 内容：

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World from Ubuntu 20.04!" << std::endl;
    return 0;
}
```

在 VSCode 集成终端中编译运行：

```bash
g++ hello.cpp -o hello && ./hello
```

输出：

```
Hello World from Ubuntu 20.04!
```

![Hello World 运行结果](images/05-hello-world.png)

### 2.6 Git 本地版本管理

配置身份并初始化仓库：

```bash
git config --global user.name  "chen"
git config --global user.email "15980179869@163.com"

cd ~/week1
git init
```

添加 `.gitignore` 排除编译产物（避免把二进制文件提交进仓库）：

```
hello
*.o
```

提交并规范分支名：

```bash
git add .
git status          # 确认只有 .gitignore 和 hello.cpp 被暂存
git commit -m "week1 submit"
git branch -M main
git log --oneline
```

![git 本地提交](images/06-git-commit.png)

### 2.7 推送到 GitHub

在 GitHub 上创建空仓库（不勾选 README / .gitignore），关联远程并推送：

```bash
git remote add origin https://github.com/chenjiayang452/week1.git
git remote -v
git push -u origin main
```

推送成功后仓库页面可见两个文件与提交记录。

![GitHub 仓库页面](images/07-github.png)

---

## 3. 遇到的问题与解决方法

### 问题 1：执行增强功能安装脚本提示"找不到命令"

- **现象**：
  ```bash
  sudo /media/$USER/VBox_GAs_*/VBoxLinuxAdditions.run
  sudo: /media/chen/VBox_GAs_*/VBoxLinuxAdditions.run: 找不到命令
  ```
- **原因分析**：路径中的 `VBox_GAs_*` 用了通配符，但 `/media/chen/` 下根本没有对应目录——说明增强功能的光盘镜像并没有真正挂载到系统里。在 VirtualBox 菜单点击"安装增强功能"时，虚拟机的光驱状态仍为 `emptydrive`。
- **尝试过程**：
  1. 先用 `ls /media/chen/` 确认目录为空，排除路径写错的可能；
  2. 检查虚拟光驱状态，确认未插入介质；
  3. 在 VirtualBox 中重新执行"设备 → 安装增强功能"，将 `VBoxGuestAdditions.iso` 挂载到 IDE 控制器；
  4. 再次 `ls /media/chen/`，出现 `VBox_GAs_7.2.22`，说明挂载成功。
- **解决**：光盘挂载后进入目录执行安装脚本即可：

  ```bash
  cd /media/chen/VBox_GAs_7.2.22
  sudo ./VBoxLinuxAdditions.run
  ```

- **经验**：Linux 报"找不到命令"时，先判断是**命令本身不存在**还是**路径不存在**。用 `ls` 逐级确认路径，比反复重敲命令有效。

### 问题 2：`git add` 与 `git commit` 报"不是 git 仓库"

- **现象**：
  ```
  $ git add
  没有指定文件，也没有文件被添加。
  $ cd
  $ git add
  fatal: 不是 git 仓库（或者任何父目录）：.git
  ```
- **原因分析**：两个独立错误叠加。① `git add` 缺少参数 `.`，该点表示"当前目录全部文件"；② 中途执行了不带参数的 `cd`，回到用户主目录 `/home/chen`，而 Git 仓库在 `/home/chen/week1`，不在仓库内执行 Git 命令自然会报错。
- **解决**：用 `pwd` 确认当前路径，回到仓库目录后再执行：

  ```bash
  cd ~/week1
  pwd            # 应输出 /home/chen/week1
  git add .
  ```

- **经验**：终端提示符 `~/week1$` 与 `~$` 的区别就是所在目录。养成执行 Git 命令前先看提示符的习惯。

### 问题 3：`git push` 失败，报 `Empty reply from server`

- **现象**：
  ```
  fatal: 无法访问 'https://github.com/chenjiayang452/week1.git/': Empty reply from server
  ```
- **原因分析**：浏览器可正常打开 GitHub，说明网络本身通畅；但 `git` 使用的 HTTPS(TLS) 连接被中断，属于国内访问 GitHub 时常见的链路干扰，与仓库配置、权限无关。
- **尝试过程**：① 先确认 `git remote -v` 中地址正确；② 多次重试推送；③ 若仍失败，可改用 SSH 并强制走 443 端口避开干扰：

  ```bash
  ssh-keygen -t ed25519 -C "你的邮箱"
  cat ~/.ssh/id_ed25519.pub          # 复制公钥到 GitHub → Settings → SSH keys

  cat >> ~/.ssh/config <<'EOF'
  Host github.com
    HostName ssh.github.com
    Port 443
    User git
  EOF

  git remote set-url origin git@github.com:用户名/仓库.git
  ssh -T git@github.com              # 验证认证
  git push -u origin main
  ```

- **解决**：改用上述方式后推送成功，仓库页面出现 `hello.cpp`、`.gitignore` 及提交记录 `8aac161 week1 submit`。
- **经验**：判断问题层次很重要——浏览器能开、`git` 不能推，说明是**协议层**问题，不是账号或仓库问题，换通道（SSH/443）比反复改配置有效。

---

## 4. 总结与心得

- **虚拟机与双系统的取舍**：双系统性能接近物理机，但需要划分独立分区、改动引导，风险高；虚拟机隔离性好、可随时回滚（快照），适合课程实验与日常开发。理解了 UEFI + ESP + GRUB 的引导链条后，两种方式在原理上是相通的。
- **Linux 排错方法**：本次两个卡点（增强功能光盘、`git add` 报错）都不是"命令写错"这么简单，而是**对系统状态没有先确认**。先用 `ls`、`pwd`、`git remote -v` 这类只读命令观察现状，再动手改，效率远高于凭猜测反复尝试。
- **工具链闭环**：VSCode + C/C++ 扩展 + `g++` 完成了"编辑 → 编译 → 运行 → 调试"的完整链路；`tasks.json` / `launch.json` 是扩展自动生成构建与调试配置的载体。
- **版本控制的理解**：Git 的四层模型——工作区 → 暂存区 → 本地仓库 → 远程仓库，分别对应 `add` → `commit` → `push`。`.gitignore` 的意义在于**只提交源代码，不提交编译产物**，这是工程习惯而非可有可无的步骤。
- **认证方式的演进**：GitHub 已取消密码认证，HTTPS 推送必须使用 Personal Access Token 或 SSH 密钥，本质是把"长期凭证"换成了"可吊销的令牌/密钥对"，安全性更高。

---

## 附：实验截图清单

- [x] VirtualBox 虚拟机配置
- [x] Ubuntu 桌面
- [x] 增强功能安装完成（`lsmod` 输出）
- [x] VSCode C/C++ 扩展与编译器配置
- [x] Hello World 编译运行结果
- [x] `git log --oneline` 本地提交记录
- [x] GitHub 仓库页面
