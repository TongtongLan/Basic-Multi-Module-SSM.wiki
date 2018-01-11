[Linux中7个用来浏览网页和下载文件的命令](http://www.linuxidc.com/Linux/2015-06/118964.htm)

# links
 Links是用C语言写的一个开源web浏览器，支持包括Linux、Windows、OS X和OS/2在内的所有主流平台。它提供了基于文本和图形界面两种版本。大多数标准的Linux发行版都默认包含了基于文本的版本。如果您的发行版中默认没有安装links，可以通过包管理工具进行安装。Elinks是links的一个衍生版本。

## 安装

 `apt-get install links`

 `yum install links`

 安装完成后，可以像下图中那样使用命令浏览任意网页。

 `links www.tecmint.com`

 在links中，可以使用键盘上的上下箭头键进行浏览。在超链接上按下右箭头会打开它，按下左箭头会返回到上一页面，按q键退出。

 如何你想安装links的图形界面版本，可能需要从[links图形界面](http://links.twibright.com/download/)下载最新的版本（version 2.9）的源代码压缩包。

 同样，也可以像下面那样使用wget下载安装。

 `wget http://links.twibright.com/download/links-2.9.tar.gz`

 `tar -xvf links-2.9.tar.gz`

 `cd links-2.9`

 `./configure –enable-graphics`

 `make`

 `make install`

**注意：links源代码的编译需要安装libpng, libjpeg, TIFF library, SVGAlib, XFree86, C Compiler 和 make这几个包。**

# links2

 Links是Twibright实验室编写的web浏览器，而Links2是基于它的一个图形化版本。Links2支持鼠标点击，设计强调速度，不支持任何CSS，在一定程度上很好地支持了HTML和JavaScript。

## 安装

 `apt-get install links2`

 `yum install links2`

# lynx

 lynx是一个基于文本的web浏览器，使用GNU GPLv2协议发布，用ISO C编写。lynx是一个可高度配置的web浏览器，是许多系统管理员的救世主，有最悠久的web浏览器之称，并且至今仍然处在积极开发中。

## 安装

 `apt-get install lynx`

 `yum install lynx`

 安装完成后，可以像下图中那样使用这个命令浏览网页。

 `lynx www.tecmint.com`

[A Command Line Web Browsing with Lynx and Links Tools](https://www.tecmint.com/command-line-web-browsers/)

# youtube-dl

 youtube-dl是一个跨平台的应用，可以用来下载youtube和另外几个网站上的视频。它主要使用python开发，使用GNU GPL协议发布，并且超越了法律约束。（youtube不允许用户下载视频，因此使用youtube-dl可能会导致违法。使用该工具之前请您仔细阅读相关法律。）

## 安装

 `apt-get install youtube-dl`

 `yum install youtube-dl`

 安装完成后，可以用如下命令像图中那样从youtube网站下载视频。

 `youtube-dl https://www.youtube.com/watch?v=ql4SEy_4xws`

[Install YouTube-DL – A Command Line Video Download Tool for Linux](https://www.tecmint.com/install-youtube-dl-command-line-video-download-tool/)

# Axel

 Axel是Linux下的一个基于命令行的下载加速器，可以对请求使用多线程和多个http和ftp连接加速。

## 安装

 `apt-get install axel`

 `yum install axel`

 Axel安装完成后，可以像下图那样使用这个命令下载任意文件。

 `axel http://mirror.cse.iitk.ac.in/archlinux/iso/2015.04.01/archlinux-2015.04.01-dual.iso`

# aria2

 aria2是一个轻量级的基于命令行的下载工具，并且支持多种协议（(HTTP, HTTPS, FTP, BitTorrent以及Metalink）。它可以使用.metalinks文件从多台服务器同时下载ISO文件。

## 安装

 `apt-get install aria2`

 `yum install aria2`

 aria2安装完成后，可以像下图那样运行这个命令下载任意文件。

 `aria2c http://cdimage.debian.org/debian-cd/7.8.0/multi-arch/iso-cd/debian-7.8.0-amd64-i386-netinst.iso`

# rTorrent

 rTorrent是基于文本，用C++编写，追求高性能的Torrent客户端。支持大部分标准的Linux发行版，包括FreeBSD和Mac OS X。

## 安装

 `apt­-get install rtorrent (基于 APT 的系统)`

 `yum install rtorrent (基于 YUM 的系统)`

 在终端中用下面的命令检查rtorrent是否正确安装

 `rtorrent`

## rTorrent的功能

### 一些有用的快捷键和使用方法

`CTRL+ q – 退出rTorrent应用程序`

`CTRL+ s – 开始下载`

`CTRL+ d – 停止运行中的下载或者移除已完成的下载`

`CTRL+ k – 停止并关闭运行中的下载`

`CTRL+ r – 在上传/下载种子之前进行Hash检查`

`CTRL+ q – 执行两次这个命令，rTorrent会直接退出而不发送“停止”信号`

`Left Arrow Key – 跳到上一屏幕`

`Right Arrow Key – 跳到下一屏幕`

# Wget

 Wget是GNU项目的一部分，名字由World Wide Web (WWW)衍生而来。Wget是用来递归下载、离线查看本地服务器HTML文件一个很好的工具，它可用于Windows， Mac，以及Linux等大部分平台。Wget能通过HTTP，HTTPS和FTP下载文件。另外，能镜像整个网站，支持代理浏览以及暂停/回复下载使得它更为有用。

 

## 安装

 由于是GNU项目的一部分，Wget捆绑在大部分标准Linux发行版中，不再需要独立下载安装。如果默认没有安装，你也可以使用apt或者yum安装。

 `apt­-get install wget (基于 APT 的系统)`

 `yum install wget (基于 YUM 的系统)`
 

##　Wget的一些基本用法

### 使用wget下载一个单独的文件.

 `wget http://www.website-name.com/file`

### 递归下载整个网站.

 `wget -r http://www.website-name.com`

### 从一个网站下载指定类型的文件(例如 pdf 和 png).

 `wget -r -A png,pdf http://www.website-name.com`

 Wget是一个很棒的工具，它允许在资源有限的机器上自定义或者过滤下载。这是镜像一个网站(Yahoo.com)的wget下载截图。

# w3m

 W3m是GPL协议下发布的基于文本的web浏览器。W3m支持表格，帧，颜色，SSL连接以及内联图像。W3m以快速浏览而出名。

 Ubuntu下使用w3m命令行模式浏览网页  http://www.linuxidc.com/Linux/2010-08/28262.htm


## 安装

 W3m在大部分Linux发行版中也是默认可用的。如果不可用的话可以用apt或者yum获取需要的安装包。

 `apt­-get install w3m (基于 APT 的系统)`
 `yum install w3m (基于 YUM 的系统)`
 

### w3m的基本使用方法

 `w3m www.tecmint.com`

# Elinks

 Elinks是基于文本的免费浏览器，用于Unix及基于Unix的系统。Elinks支持 HTTP，HTTP Cookies以及支持浏览Perl和Ruby脚本（LCTT 译注：应该是指 CGI）。也很好的支持选项卡浏览。最棒的是它支持鼠标、彩色以及支持一系列的协议，例如HTTP, FTP, SMB, Ipv4 和 Ipv6。

 
## 安装

 Elinks在大部分Linux发行版上是默认可用的。如果不是的话，可以通过apt或者yum安装。

 `apt­-get install elinks (基于 APT 的系统)`

 `yum install elinks (基于 YUM 的系统)`

 Elinks的基本使用方法

 `elinks www.tecmint.com`