memcached-win64-1.4.4-14.zip 解压这个安装包
然后管理员身份运行cmd.exe
cd D:\dev\memcached
memcached.exe -h
memcached.exe -d install
memcached.exe -d start
打开window控制面板 也就是wind7左下角那个地方 选择[控制面板]单击进去
选择[程序]单击进入
选择【打开或关闭windows功能】
找到Telnet客户端 打钩 然后确定
netstat -nao
查看是否有11211端口 有的话证明已经成功开启
telnet 127.0.0.1 11211
进入 先 按个回车键