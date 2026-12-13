---
date: 2026-12-13
title: Installing YADE on WSL Ubuntu in Windows 11
weight: 11
pre: "<b></b>"
---

Install Ubuntu 20.04 with WSL2 on Windows 11, install YADE from the official repositories, and develop remotely with VS Code.

![YADE GUI running in WSLg, with VS Code connected to WSL](win11-yade.png)

Commands starting with `wsl` run in **PowerShell**; `apt`, `ssh-keygen` and similar commands run in the **Ubuntu terminal**.

## 1. Install WSL2 and Ubuntu 20.04

In an administrator PowerShell on Windows 11:

```
wsl --install
wsl --install -d Ubuntu-20.04
wsl --update
```

After rebooting, start Ubuntu for the first time and set a Linux user name and password. Back in PowerShell, check:

```
wsl -l -v
```

`VERSION` should be 2. If the default Ubuntu was installed as well and you only want to keep 20.04, run `wsl --unregister Ubuntu` (not `Ubuntu-20.04`).

## 2. Install YADE

In the Ubuntu terminal:

```
sudo apt update
sudo apt install -y yade
```

Verify:

```
yade --version
yade --test
yade --check
```

Running:

- GUI: run `yade`; WSLg on Windows 11 shows the window
- Batch runs: `yade-batch script.py`
- If the 3D view is black or OpenGL errors appear: `export LIBGL_ALWAYS_SOFTWARE=1`
  - or add this to `~/.bashrc`:

  ```
  alias yade='LIBGL_ALWAYS_SOFTWARE=1 QT_X11_NO_MITSHM=1 QT_OPENGL=software yade'
  ```

## 3. Remote development with VS Code

Install VS Code and the **Remote - WSL** extension on Windows, then in the Ubuntu terminal go to the project folder and run:

```
code .
```

VS Code on Windows now edits the code inside WSL.

## 4. Useful paths

- Ubuntu files from Windows: type `\\wsl$\Ubuntu-20.04\` in the Explorer address bar
- Ubuntu home: `/home/<user>`; Windows drives: `/mnt/c`, `/mnt/e`
- WSL virtual disk (newer WSL no longer keeps it in the AppX package folder):
  `C:\Users\<user>\AppData\Local\wsl\{GUID}\ext4.vhdx`
- Find the real location of a distribution (PowerShell):

```
Get-ChildItem HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss | ForEach-Object { Get-ItemProperty $_.PSPath | Select-Object DistributionName, BasePath }
```

References: [WSL install guide](https://learn.microsoft.com/en-us/windows/wsl/install) · [YADE installation](https://yade-dem.org/doc/installation.html)
