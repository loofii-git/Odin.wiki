 **1. 下载源码包**

你可以使用下面命令安装5.0.3版本，也可以去[Redis官网](https://redis.io/download)选择需要的版本。

    wget http://download.redis.io/releases/redis-5.0.3.tar.gz

 **2. 解压并进入redis目录**

    cd /usr/local
    tar xzf /root/redis-4.0.1.tar.gz
    mv redis-4.0.1 redis
    cd redis

 **3. 编译安装**

    make && make install

**4. 拷贝配置文件**

    cp redis.conf /etc/

**5. 查看参数**

    redis-server --help

**6. 查看版本信息**

    redis-server -v
    
**7. 启动redis**

    redis-server /etc/redis.conf

**8. 退出关闭**

    Ctrl+z
    
**9. 设置后台运行**

    vim /etc/redis.conf
    #修改 `daemonize no` 为 `daemonize yes`
    
**10. 设置开机启动脚本/etc/init.d/redis**

    #!/bin/sh
    # chkconfig: 2345 10 90  
    # description: Start and Stop redis   
    
    REDISPORT=6379
    EXEC=/usr/local/redis/src/redis-server
    CLIEXEC=/usr/local/redis/src/redis-cli
    
    PIDFILE=/var/run/redis_${REDISPORT}.pid
    CONF="/etc/redis.conf"
    
    case "$1" in
        start)
            if [ -f $PIDFILE ]
            then
                    echo "$PIDFILE exists, process is already running or crashed"
            else
                    echo "Starting Redis server..."
                    $EXEC $CONF &
            fi
            ;;
        stop)
            if [ ! -f $PIDFILE ]
            then
                    echo "$PIDFILE does not exist, process is not running"
            else
                    PID=$(cat $PIDFILE)
                    echo "Stopping ..."
                    $CLIEXEC -p $REDISPORT shutdown
                    while [ -x /proc/${PID} ]
                    do
                        echo "Waiting for Redis to shutdown ..."
                        sleep 1
                    done
                    echo "Redis stopped"
            fi
            ;;
        restart)
            "$0" stop
            sleep 3
            "$0" start
            ;;
        *)
            echo "Please use start or stop or restart as first argument"
            ;;
    esac

**注意修改权限：**`chmod 777 /etc/init.d/redis`

**11. 测试开机启动**

	chkconfig redis on
    reboot
    
    [root@localhost ~]# ps aux | grep redis
    root     10219  0.0  0.2  50296  9728 ?        Ssl  16:30   0:00 /usr/local/redis/src/redis-server 127.0.0.1:6379
    root     10336  0.0  0.0 112716   980 pts/0    S+   16:30   0:00 grep --color=auto redis

**12. 基本命令**

    [root@localhost ~]# service redis start
    [root@localhost ~]# service redis restart
    [root@localhost ~]# service redis stop
