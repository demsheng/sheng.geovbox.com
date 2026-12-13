---
title: gmt
weight: 10
pre: "<b></b>"
---

## Windows 下安装 GMT

https://gmt.geovbox.com/docs/install_gmt/

## Linux 下安装 GMT（源码编译，GMT 5.4.5）

参考：https://docs.gmt-china.org/5.4/install/linux/

> 发行版自带的 GMT 版本较旧（如 `sudo apt-get install gmt gmt-dcw gmt-gshhg`），推荐源码编译。

### 1. 安装依赖

Ubuntu/Debian：

```bash
sudo apt-get update
sudo apt-get install gcc g++ cmake make libc6
sudo apt-get install ghostscript libnetcdf-dev libcurl4-gnutls-dev
# 可选
sudo apt-get install libgdal-dev liblapack3 libglib2.0-dev libpcre3-dev libfftw3-dev
```

CentOS/RHEL/Fedora（CentOS 需先装 `epel-release`）：

```bash
sudo yum install epel-release
sudo yum install gcc gcc-c++ cmake make glibc
sudo yum install ghostscript netcdf-devel libcurl-devel
# 可选
sudo yum install gdal-devel lapack-devel glib2-devel pcre-devel fftw-devel
```

检查：

```bash
nc-config --has-nc4   # 必须输出 yes
gs --version          # 不要用 9.27（有裁图 bug）
```

### 2. 下载

```bash
wget http://mirrors.ustc.edu.cn/gmt/gmt-5.4.5-src.tar.gz
wget http://mirrors.ustc.edu.cn/gmt/gshhg-gmt-2.3.7.tar.gz
wget http://mirrors.ustc.edu.cn/gmt/dcw-gmt-1.1.4.tar.gz
```

或者从 `我的网盘/geovbox.com/ZDEM_requriements` 下载

### 3. 编译安装

```bash
tar -xvf gmt-5.4.5-src.tar.gz
tar -xvf gshhg-gmt-2.3.7.tar.gz
tar -xvf dcw-gmt-1.1.4.tar.gz
mv gshhg-gmt-2.3.7 gmt-5.4.5/share/gshhg
mv dcw-gmt-1.1.4  gmt-5.4.5/share/dcw-gmt
cd gmt-5.4.5/

cat > cmake/ConfigUser.cmake << 'EOF'
set (CMAKE_INSTALL_PREFIX "$ENV{HOME}/bin/GMT-5.4.5")
set (COPY_GSHHG TRUE)
set (COPY_DCW TRUE)
set (GMT_INSTALL_MODULE_LINKS FALSE)
set (GMT_USE_THREADS TRUE)
EOF

mkdir build && cd build
cmake ..
make -j
make -j install
```

- `cmake ..` 输出中应能看到 GSHHG、DCW、NetCDF 被找到；出错就删掉 `build` 重来。
- Anaconda 用户：编译前先在 `~/.bashrc` 里注释掉 Anaconda 的环境变量，避免链接到它自带的 netCDF/GDAL/FFTW。
- 若 `make -j` 卡死，去掉 `-j`。

### 4. 环境变量

加入 `~/.bashrc`：

```bash
export GMT5HOME=$HOME/bin/GMT-5.4.5
export PATH=${GMT5HOME}/bin:$PATH
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${GMT5HOME}/lib
```

### 5. 测试

```bash
source ~/.bashrc
gmt --version   # 输出 5.4.5 即成功
```
