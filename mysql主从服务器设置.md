首先下载mysql-5.7.20-winx64.zip压缩包 然后解压\n
我解压到自己指定的目录！
Navicat for MySQL  下载安装这个 然后破解
services.msc 
sc delete mysql3307 删除服务 需要服务是停止的才行
------------------------------------------------------------
【**主数据库my.ini配置**】
需要新建my.ini 这是主数据库服务配置
[mysqld]
port=3307
log-bin=mysql-bin
server-id=110
basedir="d:/dev/mysql3307"
datadir="d:/dev/mysql3307/data"
sql-mode="STRICT_ALL_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_ZERO_DATE,NO_ZERO_IN_DATE,NO_AUTO_CREATE_USER"
------------------------------------------------------------
D:\dev\mysql3307\bin\mysqld -install MySQL3307 --defaults-file="D:\dev\mysql3307\my.ini"
mysqld --initialize-insecure --user=mysql
路径 需要在指定主服务器数据库bin 路径中 生成 data文件夹
SQL命令
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'::1' IDENTIFIED BY '123456'; 
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'127.0.0.1' IDENTIFIED BY '123456'; 
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'localhost' IDENTIFIED BY '123456'; 
[查询主服务器状态]
show master status;
---file---------------position---执行上边的show master status 指令之后会出现下面在这个结果
根据这俩个字段的值值配置从服务器的指令数值
mysql-bin.000003     4079
------------------------------------------------------------
【**从数据库my.ini配置**】
[mysqld]
basedir = "d:/dev/mysql3308"
datadir = "d:/dev/mysql3308/data"
port=3308
log-bin=mysql-bin
server-id=111
log_slave_updates=1
read_only=1
sql-mode="STRICT_ALL_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_ZERO_DATE,NO_ZERO_IN_DATE,NO_AUTO_CREATE_USER"
------------------------------------------------------------
D:\dev\mysql3308\bin\mysqld -install MySQL3308 --defaults-file="D:\dev\mysql3308\my.ini"
mysqld --initialize-insecure --user=mysql
路径 需要在指定从服务器数据库bin 路径中 生成 data文件夹
[设置从服务器]
--->master_log_file是上边主服务器show master status的值 master_log_pos这俩个值和上边的值一一对应
change master to MASTER_HOST='127.0.0.1',
MASTER_PORT=3307,
MASTER_USER='repl',
MASTER_PASSWORD='123456',
master_log_file='mysql-bin.000003',
master_log_pos=4079;
[启动从服务器] start slave;
[查看是否配置成功]show slave status;
------------------------------------------------------------