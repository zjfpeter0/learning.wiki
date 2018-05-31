# 端口占用的解决方法
* netstat -aon | findstr "1099"  查找使用1099端口的进程PID
* tasklist | findstr 21268 查看进程的详细信息
* taskkill -F -PID 17328终止进程

