> 目前提供一键搭建`LNMP`服务器开发环境的有很多，这里提供 [**OneinStack**](https://oneinstack.com/) 和 [**LNMP一键安装包**](https://lnmp.org/) 两种快速搭建方案。为便于后期产品维护，这里强烈建议使用前者： [**OneinStack**](https://oneinstack.com/)

    这里以 OneinStack 为例：

### 1、选择配置
首先我们打开[`OneinStack`](https://oneinstack.com/)网站：![OneinStack](http://github.com/loofii-git/Source/raw/master/OneinStackInstall.png)
这里我们貌似有很多选项，但我们只要一个就行了。这里我们推荐选择 [自动安装](https://oneinstack.com/auto/) ，如果你选择了[交互安装](https://oneinstack.com/install/)或者[下载](https://oneinstack.com/download/)安装页不要慌，按照步骤进行就可以了。

假设你都按照步骤进行到了这一步的话，至少我相信你已经看见了以下配置界面：
![OneinStackConfig](http://github.com/loofii-git/Source/raw/master/OneinStackConfig.png)
这么多的配置项该怎么选择好呢？最简单的方法：全选 + 版本最高。然后`“复制安装命令”`即可，如果你拥有选择困难症，你也可以直接复制以下命令：

    wget -c http://mirrors.linuxeye.com/oneinstack-full.tar.gz && tar xzf oneinstack-full.tar.gz && ./oneinstack/install.sh --nginx_option 1 --php_option 8 --phpcache_option 1 --php_extensions zendguardloader,ioncube,sourceguardian,imagick,gmagick,fileinfo,imap,ldap,phalcon,redis,memcached,memcache,mongodb,swoole,xdebug --phpmyadmin  --db_option 2 --dbinstallmethod 1 --dbrootpwd oneinstack --pureftpd  --redis  --memcached  --hhvm  --iptables  --reboot 
**请注意**：这里我们选择了`fileinfo`扩展，因环境需要，安装时会消耗很大一段时间，如不需要可以不安装，节约时间。但是这里提示，如果后续安装同样会消耗你一定的精力，因此这里建议直接安装`fileinfo`，虽然编译会占用大量的资源和时间。

### 2、安装环境

> 这里我已经默认你已经有了一台服务器，如果没有的话建议，国内阿里云 **`轻量级应用服务器`** 或者 **`ECS`** 、腾讯云或者百度云注册即可。注意区别**不要买成了虚拟主机**。然后登陆，远程工具这里推荐`Xshell`或者`finalshell`或者你喜欢的远程工具，`FTP`工具推荐使用`WinSCP`或者你喜欢的工具。

到这里，假设你已经登陆了你的服务器，例如下图所示：
![OneinStackConfig](http://github.com/loofii-git/Source/raw/master/loginshell.png)
那么你可以直接粘贴配置命令了，类似如下：
![OneinStackConfig](http://github.com/loofii-git/Source/raw/master/pasteinstruction.png)
然后回车就可以等待了。这里有重启`reboot`指令，因此等待到关机重启，你就搭建成功了。

### 3、管理服务

Nginx/Tengine/OpenResty:

    service nginx {start|stop|status|restart|reload|configtest}

MySQL/MariaDB/Percona:

    service mysqld {start|stop|restart|reload|status}

PostgreSQL:

    service postgresql {start|stop|restart|status}

MongoDB:

    service mongod {start|stop|status|restart|reload}

PHP:

    service php-fpm {start|stop|restart|reload|status}

HHVM:

    service supervisord {start|stop|status|restart|reload}

Apache:

    service httpd {start|restart|stop}

Tomcat:

    service tomcat {start|stop|status|restart}
    
Pure-Ftpd:

    service pureftpd {start|stop|restart|status}
    
Redis:

    service redis-server {start|stop|status|restart}
    
Memcached:

    service memcached {start|stop|status|restart|reload}

### 4、添加附加组件

    ~/oneinstack/addons.sh
    
### 5、虚拟主机
添加

    ~/oneinstack/vhost.sh
删除

    ~/oneinstack/upgrade.sh --oneinstack #升级脚本工具，不影响正在运行环境
    ~/oneinstack/vhost.sh --del
    
### 6、管理FTP账号
    ~/oneinstack/pureftpd_vhost.sh

### 7、备份
    ~/oneinstack/backup_setup.sh # Set backup options
例如：

	~/oneinstack/backup.sh # Start backup, You can add cron jobs
	  # crontab -l # Examples 
	    0 1 * * * ~/oneinstack/backup.sh  > /dev/null 2>&1 &
	    
### 8、更新版本
    ~/oneinstack/upgrade.sh

### 9、卸载
    ~/oneinstack/uninstall.sh