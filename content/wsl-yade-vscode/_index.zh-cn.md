---
date: 2026-12-13
title: Win11 安装 WSL Ubuntu YADE
weight: 11
pre: "<b></b>"
---

在 Windows 11 上用 WSL2 安装 Ubuntu 20.04，并通过官方软件源安装 YADE，最后用 VS Code 远程开发。

![在 WSLg 中运行 YADE 图形界面，VS Code 远程连接 WSL](win11-yade.png)


`wsl` 开头的命令在 **PowerShell** 中执行；`apt`、`ssh-keygen` 等命令在 **Ubuntu 终端**中执行。

## 1. 安装 WSL2 与 Ubuntu 20.04

win11 管理员 PowerShell：

```
wsl --install
wsl --install -d Ubuntu-20.04
wsl --update
```

重启后首次启动 Ubuntu，设置 Linux 用户名和密码。回到 PowerShell 检查：

```
wsl -l -v
```

`VERSION` 应为 2。如果之前顺带装了默认 Ubuntu，只想保留 20.04，可执行 `wsl --unregister Ubuntu`（不要写成 `Ubuntu-20.04`）。

## 2. 安装 YADE

在 Ubuntu 终端执行：

``` 
sudo apt update
sudo apt install -y yade
```

验证：

```
yade --version
yade --test
yade --check
```

运行方式：

- 图形界面：直接执行 `yade`，Win11 的 WSLg 会显示窗口
- 批量计算：`yade-batch 脚本.py`
- 图形黑屏或 OpenGL 报错时：`export LIBGL_ALWAYS_SOFTWARE=1`
  - 以下环境变量，加入 `~/.bashrc`：

  ```
  alias yade='LIBGL_ALWAYS_SOFTWARE=1 QT_X11_NO_MITSHM=1 QT_OPENGL=software yade'
  ```

## 3. VS Code 远程连接

Windows 安装 VS Code 和 **Remote - WSL** 插件，然后在 Ubuntu 终端进入项目目录执行：

```
code .
```

即可用 Windows 上的 VS Code 编辑 WSL 中的代码。

## 4. 常用路径

- Windows 访问 Ubuntu 文件：资源管理器地址栏输入 `\\wsl$\Ubuntu-20.04\`
- Ubuntu 家目录：`/home/<用户名>`；Windows 磁盘：`/mnt/c`、`/mnt/e`
- WSL 虚拟磁盘（新版 WSL 不在 AppX 包目录）：
  `C:\Users\<用户名>\AppData\Local\wsl\{GUID}\ext4.vhdx`
- 查询发行版实际路径（PowerShell）：

```
Get-ChildItem HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss | ForEach-Object { Get-ItemProperty $_.PSPath | Select-Object DistributionName, BasePath }
```

参考：[WSL 安装文档](https://learn.microsoft.com/zh-cn/windows/wsl/install) · [YADE 安装文档](https://yade-dem.org/doc/installation.html)
