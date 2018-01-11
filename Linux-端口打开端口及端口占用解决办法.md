# 打开端口（可解决因防火墙导致同一局域网无法访问问题）

通过终端添加端口

`/sbin/iptables -I INPUT -p tcp --dport 80 -j ACCEPT`

保存对iptables配置文件的修改

`/etc/rc.d/init.d/iptables save`

重启 iptables 防火墙

`/etc/init.d/iptables restart`

查看结果

`/etc/init.d/iptables restart`

# 解决端口占用（Address already in use）

查看端口进程

`netstat -lnp|grep 80`  获取相应进程号（pid）

查看端口对应进程详细信息

`ps pid`

杀掉进程

`sudo kill -9 pid`