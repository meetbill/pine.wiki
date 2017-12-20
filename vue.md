## vue

[官方教程](https://cn.vuejs.org/v2/guide/)

## Linux 下 nodejs 安装

> * (1) [下载 nodejs](https://nodejs.org/en/download/) 中的 `Linux Binaries (x86/x64)` 64位
> * (2) xz -d node-v8.9.3-linux-x64.tar.xz
> * (3) tar -xvf node-v8.9.3-linux-x64.tar
> * (4) mv node-v8.9.3-linux-x64 /opt/nodejs
> * (5) 创建软连接 
>   * ln -s /opt/nodjs/bin/node  /usr/local/bin/
>   * ln -s /opt/nodjs/bin/npm  /usr/local/bin/
> * (6) 检验 
>   * node -v
>   * npm -v