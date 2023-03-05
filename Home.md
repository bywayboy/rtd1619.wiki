## 云联芯 RTD1619 OpenWRT 22.03 适配

### 1. 编译安装.

```shell
make menuconfig
```

选择配置如下:

> Target System: (Realtek RTD Media SoC)  
> Subtarget (Realtek RTD1619b Based Boards)
> Target Profile (Realtek BleedingEdge eMMC board for Router 2GB)




### 2. 没有Wifi6 
打开配置: CONFIG_DRIVER_11AC_SUPPORT
目前该项配置已经存在于 mac80211的rtkwifiu中. 选中无线驱动回自动打开. 


### 3. 刷机方法:

1. 准备一个U盘. 格式化成 FAT. 注意 分区格式不是GPT. 否则U-Boot将无法识别.
2. 制作刷机U盘。
```shell
mv openwrt-rtd1xxx-rtd1619b-bleedingedge-emmc-2gb-router-squashfs-install.img install.img
tar -xvf install.img
mv generic/* ./
cp -r * /Volumes/USB/
```

3. 将U盘插入路由器的USB口, 使用typeC 线缆连接路由器的typeC口. 并连接终端, 波特率是: 460800.
4. 上电按ESC按. 在出现 Realtek> 提示符后 输入 `go ru` 命令进行刷机. 整个过程大约1分钟可以完成。
