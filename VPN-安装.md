客户端安装：
https://github.com/shadowsocks/shadowsocks-iOS/releases
1. Mac 安装ss-local 客户端
             brew services start shadowsocks-libev
2.   vim  /usr/local/etc/shadowsocks-libev.json
3. 启动 /usr/local/opt/shadowsocks-libev/bin/ss-local -c /usr/local/etc/shadowsocks-libev.json



server快速安装：
安装Python版ssserver
wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh chmod +x shadowsocks.sh ./shadowsocks.sh 2>&1 | tee shadowsocks.log