---
title: gmt
weight: 10
pre: "<b></b>"
---

## Installing GMT on Windows

https://gmt.geovbox.com/docs/install_gmt/ (in Chinese)

## Installing GMT on Linux (from source, GMT 5.4.5)

Reference: https://docs.gmt-china.org/5.4/install/linux/

> The GMT packages shipped by distributions are old (e.g. `sudo apt-get install gmt gmt-dcw gmt-gshhg`); building from source is recommended.

### 1. Install dependencies

Ubuntu/Debian:

```bash
sudo apt-get update
sudo apt-get install gcc g++ cmake make libc6
sudo apt-get install ghostscript libnetcdf-dev libcurl4-gnutls-dev
# optional
sudo apt-get install libgdal-dev liblapack3 libglib2.0-dev libpcre3-dev libfftw3-dev
```

CentOS/RHEL/Fedora (CentOS needs `epel-release` first):

```bash
sudo yum install epel-release
sudo yum install gcc gcc-c++ cmake make glibc
sudo yum install ghostscript netcdf-devel libcurl-devel
# optional
sudo yum install gdal-devel lapack-devel glib2-devel pcre-devel fftw-devel
```

Check:

```bash
nc-config --has-nc4   # must print yes
gs --version          # avoid 9.27 (it crops figures)
```

### 2. Download

```bash
wget http://mirrors.ustc.edu.cn/gmt/gmt-5.4.5-src.tar.gz
wget http://mirrors.ustc.edu.cn/gmt/gshhg-gmt-2.3.7.tar.gz
wget http://mirrors.ustc.edu.cn/gmt/dcw-gmt-1.1.4.tar.gz
```

or from my cloud drive: `geovbox.com/ZDEM_requriements`

### 3. Build and install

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

- The output of `cmake ..` should show GSHHG, DCW and NetCDF as found; if not, delete `build` and start again.
- Anaconda users: comment out Anaconda's environment variables in `~/.bashrc` before building, so GMT does not link against Anaconda's netCDF/GDAL/FFTW.
- If `make -j` hangs, drop `-j`.

### 4. Environment variables

Add to `~/.bashrc`:

```bash
export GMT5HOME=$HOME/bin/GMT-5.4.5
export PATH=${GMT5HOME}/bin:$PATH
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${GMT5HOME}/lib
```

### 5. Test

```bash
source ~/.bashrc
gmt --version   # prints 5.4.5 on success
```
