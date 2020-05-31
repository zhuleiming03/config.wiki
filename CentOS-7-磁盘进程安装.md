[磁盘管理](###磁盘管理)

[进程管理](###进程管理)

[环境安装](#环境安装)




### 磁盘管理
#### 磁盘空间容量查询
> df -h
#### 当前目录容量查询
检查当前目录下各个文件所占容量
> du -h

检查根目录下每个目录所占容量    
du -sm [目录]/* 
> du -sm /home/* -h

&nbsp;
### 进程管理
ps 查看当前系统中正在执行的各种进程的信息
* -a 显示当前终端运行的所有的进程信息
* -u 以用户的信息显示进程
* -x 显示后台运行进程的参数
* -ef 显示父进程的信息   

| 在Linux中充当管道命令，比如 A|B 中的 A 输出结果是 B 的输入  
* grep 查找文件中符合条件的字符串
> ps -aux|grep usr

pstree 查看进程关系
* -p 显示父 id
* -u 显示用户组
> pstree -pu

终止进程 kill -9 [PID]
> kill -9 86878

&nbsp;
# 环境安装
#### rpm
安装
> rpm -ivh jdk-8u251-linux-x64.rpm

检查 jdk 是否存在
> rpm -qa|grep jdk

卸载
> rpm -e --nodeps jdk1.8-1.8.0_251-fcs.x86_64

配置环境变量
> vim /etc/profile 

新增
> JAVA_HOME=/usr/java/jdk1.8.0_251-amd64   
export JAVA_HOME   
PATH=$JAVA_HOME/bin:$PATH   
export PATH   
CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/jre/lib/tools.jar   
export CLASSPATH

刷新配置
> source /etc/profile

#### 解压缩
#### yum

