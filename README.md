# v2raya-openwrt

opkg feed of v2rayA for OpenWrt users.

[简体中文](README.zh-cn.md)

## How to install

1. Add v2rayA usign key

   > Make sure package `wget-ssl` or `libustream` is installed on your device

   ```sh
   wget https://downloads.sourceforge.net/project/v2raya/openwrt/v2raya.pub -O /etc/opkg/keys/94cc2a834fb0aa03
   ```

2. Import v2rayA feed

   ```sh
   echo "src/gz v2raya https://downloads.sourceforge.net/project/v2raya/openwrt/$(. /etc/openwrt_release && echo "$DISTRIB_ARCH")" | tee -a "/etc/opkg/customfeeds.conf"
   ```

3. Update feeds

   ```sh
   opkg update
   ```

4. Install v2rayA and its dependencies

   v2rayA 2.5.x requires a matching `v2raya-core`. A fresh install pulls it in automatically. When upgrading, update both packages together and check that `v2raya --version` and `v2raya_core version` report the same v2rayA release.

   ```sh
   opkg install v2raya

   # Check your firewall implementation
   # Install the following packages for the nftables-based firewall4 (command -v fw4)
   # Generally speaking, install them on OpenWrt 22.03 and later
   opkg install kmod-nft-tproxy
   # Install the following packages for the iptables-based firewall3 (command -v fw3)
   # Generally speaking, install them on OpenWrt 21.02 and earlier
   opkg install iptables-mod-conntrack-extra \
     iptables-mod-extra \
     iptables-mod-filter \
     iptables-mod-tproxy \
     kmod-ipt-nat6

   # Install before first start if the router cannot download geodata from GitHub.
   # opkg install v2fly-geoip v2fly-geosite
   ```

   If another package already provides `geoip.dat` and `geosite.dat` in `/usr/share/v2ray/`, reuse them instead of installing conflicting packages:

   ```sh
   mkdir -p /usr/share/v2raya
   for file in geoip.dat geosite.dat; do
     [ -s "/usr/share/v2ray/$file" ] && ln -s "../v2ray/$file" "/usr/share/v2raya/$file"
   done
   ```

## How to use

- Method 1 - Configure via LuCI interface (for __OpenWrt 21.02 and higher__ version only)

   1. Install LuCI app

      ```sh
      opkg install luci-app-v2raya
      ```

   2. Visit `http://<your_router_ip>/cgi-bin/luci/admin/services/v2raya` and complete setup.

- Method 2 - Configure via cli

   1. Setup v2rayA

      ```sh
      # For advanced usage, please see /etc/config/v2raya
      uci set v2raya.config.enabled='1'
      uci commit v2raya
      ```

   2. Start v2rayA

      ```sh
      /etc/init.d/v2raya start
      ```

   3. Visit v2rayA webUI and enjoy

      `http://<your_router_ip>:2017`
