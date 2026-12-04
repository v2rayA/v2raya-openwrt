# v2raya-openwrt

适用于 OpenWrt 用户的 v2rayA opkg 软件源。

[English](README.md)

## 安装方法

1. 导入 v2rayA 签名文件

   > 请确认软件包 `wget-ssl` 或 `libustream` 已经正确地安装在您的设备上

   ```sh
   wget https://downloads.sourceforge.net/project/v2raya/openwrt/v2raya.pub -O /etc/opkg/keys/94cc2a834fb0aa03
   ```

2. 添加 v2rayA 软件源

   ```sh
   echo "src/gz v2raya https://downloads.sourceforge.net/project/v2raya/openwrt/$(. /etc/openwrt_release && echo "$DISTRIB_ARCH")" | tee -a "/etc/opkg/customfeeds.conf"
   ```

3. 更新软件源

   ```sh
   opkg update
   ```

4. 安装 v2rayA 及其依赖

   v2rayA 2.5.x 需要同版本的 `v2raya-core`。首次安装时会自动安装该依赖。升级时请同时更新这两个软件包，并用 `v2raya --version` 和 `v2raya_core version` 确认二者的 v2rayA 版本一致。

   ```sh
   opkg install v2raya

   # 检查你的防火墙实现
   # 为基于 nftables 的 firewall4 (command -v fw4) 安装下列软件包
   # 一般来说，在 OpenWrt 22.03 或更新版本中安装它们
   opkg install kmod-nft-tproxy
   # 为基于 iptables 的 firewall3 (command -v fw3) 安装下列软件包
   # 一般来说，在 OpenWrt 21.02 或更早版本中安装它们
   opkg install iptables-mod-conntrack-extra \
     iptables-mod-extra \
     iptables-mod-filter \
     iptables-mod-tproxy \
     kmod-ipt-nat6

   # 如果路由器无法从 GitHub 下载地理数据，请在首次启动前安装
   # opkg install v2fly-geoip v2fly-geosite
   ```

   如果其他软件包已在 `/usr/share/v2ray/` 中提供 `geoip.dat` 和 `geosite.dat`，可以直接复用这两个文件，避免软件包冲突：

   ```sh
   mkdir -p /usr/share/v2raya
   for file in geoip.dat geosite.dat; do
     [ -s "/usr/share/v2ray/$file" ] && ln -s "../v2ray/$file" "/usr/share/v2raya/$file"
   done
   ```

## 使用方法

- 方法一：通过 LuCI 界面配置（仅适用于 __OpenWrt 21.02 或更高版本__）

   1. 安装 LuCI app
      ```sh
      opkg install luci-app-v2raya luci-i18n-v2raya-zh-cn
      ```

   2. 访问 `http://<your_router_ip>/cgi-bin/luci/admin/services/v2raya` 并完成配置。

- 方法二：通过命令行配置

   1. 配置 v2rayA

      ```sh
      # 详细配置请参见 /etc/config/v2raya
      uci set v2raya.config.enabled='1'
      uci commit v2raya
      ```

   2. 启动 v2rayA

      ```sh
      /etc/init.d/v2raya start
      ```

   3. 访问 v2rayA webUI 面板并完成设置

      `http://<your_router_ip>:2017`
