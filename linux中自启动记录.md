 在linux中 启动脚本一般会放在/etc/init.d 中，如mysql.server 
 通过chkconfig 命令可对启动服务进行管理。
 /etc/rc0--rc6 文件夹表示 服务器各个状态下执行脚本。 如 开机  关机 重启等，详细可查看chkconfig --level 的使用。