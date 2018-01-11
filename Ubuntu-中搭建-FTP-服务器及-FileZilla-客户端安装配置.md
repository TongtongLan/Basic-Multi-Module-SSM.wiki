# 搭建FTP服务器

* 在linux中使用的FTP是vsftp

* FTP可以有三种登入方式分别是：

1. 匿名登录方式：不需要用户密码

1. 本地用户登入：使用本地用户和密码登入

1. 虚拟用户方式：也是使用用户和密码登入，但是该用户不是linux中创建的用户

## 安装 vsftpd

`sudo apt-get install vsftpd`

安装完后，ftp的配置文件在

`cat /etc/vsftpd.conf| grep -v ^#`

打开、关闭以及重启FTP服务

`sudo /etc/init.d/vsftpd start`

`sudo /etc/init.d/vsftpd stop`

`sudo /etc/init.d/vsftpd restart`

ftp服务器的目录位置在 /srv/ftp， 这也是匿名用户访问时的根目录。可以使用下列命令来间接更改目录

`cd /srv`

`sudo rm -d ftp`

`cd ~/`

`mkdir ftp`

`sudo ln -s ftp /srv/ftp`

## 配置vsftpd.conf

`cat /etc/vsftpd/vsftpd.conf |grep -v '^#';`

![vsftpd.cong](https://images2015.cnblogs.com/blog/135426/201604/135426-20160407194508031-1172136549.png)


> anonymous_enable=YES #允许匿名用户登录

> local_enable=YES #允许使用本地用户账号登陆

> write_enable=YES #允许ftp用户写数据

> connect_from_port_20=YES #通过20端口传输数据

> anon_upload_enable=NO  #禁止匿名用户上传和创建文件夹

> anon_mkdir_write_enable=NO #禁止匿名用户创建文件夹

### 其他参数说明

> ftpd_banner=welcome to ftp service ：设置连接服务器后的欢迎信息

> idle_session_timeout=60 ：限制远程的客户机连接后，所建立的控制连接，在多长时间没有做任何的操作就会中断(秒)

> data_connection_timeout=120 ：设置客户机在进行数据传输时,设置空闲的数据中断时间

> accept_timeout=60 设置在多长时间后自动建立连接

> connect_timeout=60 设置数据连接的最大激活时间，多长时间断开，为别人所使用;

> max_clients=200 指明服务器总的客户并发连接数为200

> max_per_ip=3 指明每个客户机的最大连接数为3

> local_max_rate=50000(50kbytes/sec)  本地用户最大传输速率限制

> anon_max_rate=30000匿名用户的最大传输速率限制

> pasv_min_port=端口

> pasv-max-prot=端口号 定义最大与最小端口，为0表示任意端口;为客户端连接指明端口;

> listen_address=IP地址 设置ftp服务来监听的地址，客户端可以用哪个地址来连接;

> listen_port=端口号 设置FTP工作的端口号，默认的为21

> local_root=path 无论哪个用户都能登录的用户，定义登录帐号的主目录, 若没有指定，则每一个用户则进入到个人用户主目录;

> chroot_local_user=yes/no 是否锁定本地系统帐号用户主目录(所有);锁定后，用户只能访问用户的主目录/home/user;

> chroot_list_enable=yes/no 启用不锁定用户在主目录的名单

> chroot_list_file=/etc/vsftpd/chroot_list指定列表文件

> userlist_enable=YES/NO 是否加载用户列表文件;

> userlist_deny=YES 表示上面所加载的用户允许登录;

> userlist_file=/etc/vsftpd/user_list 指定列表文件；

注意：使用了vsftpd.user_list后，要在其中加入anonymous才能使用匿名用户登录，如以下内容，表示只有匿名用户和名为ftp的用户，以及本地用户ubuntu可以登录

anonymous

ftp

ubuntu

## 匿名用户登录

> 在/srv/ftp下建立pub用于匿名用户上传的文件，并更改其权限

`cd /srv/ftp`

`sudo mkdir pub`

`sudo chown ftp:ftp pub`

## 本地用户登录

创建用户ftpuser，并创建用户目录，注意：此处若不创建用户目录，直接连接FTP服务器，会出现`500 OOPS: cannot change directory:/home/ftpuser`异常

`useradd  -d  "/home/ftpuser"   -m   -s "/bin/bash" ftpuser`  

设置用户只能ftp不能登入

`usermod -s /sbin/nologin ftpuser`

设置用户密码

`passwd ftpusr`

* 使用ftp命令登录

`ftp localhost`

`ubuntu      // 输入本地用户名，匿名用户时，输入 anonymous，密码不输即可`

`********       // 输入本地用户密码`

`ls /        // 显示根目录`

* 使用浏览器登录

浏览器输入 `ftp://localhost/` 回车，提示输入用户名及密码

登录后浏览器显示文件目录

# FileZilla 客户端安装配置

## 安装

`sudo apt-get install filezilla`

启动vsftpd

`service vsftpd start`

查看 vsftpd 状态

`service vsftpd status`

关闭 vsftpd 服务

`service vsftpd stop`

查看ftp进程端口号

`sudo netstat -apn | grep vsftpd`

启动 filezilla 软件，添加主机名、用户名、用户密码、端口号21，点击“快速连接”即可连接到服务器



