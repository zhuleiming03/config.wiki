[目录操作](#目录操作)

[文件操作](#文件操作)

[磁盘操作](#磁盘操作)

[查找命令](#查找命令)

[进程操作](#进程操作)  
* [进程查看](#进程查看)
* [进程启动](#进程启动)
* [进程终止](#进程终止)

[防火墙操作](#防火墙操作)
* [端口查询](#端口查询)
* [防火墙配置](#防火墙配置)

[安装操作](#安装操作)   
* [环境变量配置](#环境变量配置)
* [rpm](#rpm)
* [tar](#tar)
* [yum](#yum)


&nbsp;
# 目录操作



&nbsp;
# 文件操作



&nbsp;
# 磁盘操作
#### 磁盘空间容量查询
> df -h
#### 当前目录容量查询
检查当前目录下各个文件所占容量
> du -h

检查根目录下每个目录所占容量     
> du -sm /home/* -h



&nbsp;
# 查找命令
| 在Linux中充当管道命令，比如 A|B 中的 A 输出结果是 B 的输入  
#### grep 
查找文件中符合条件的字符串
> ps -aux|grep usr

&nbsp;
# 进程操作
### 进程查看
#### ps   
查看当前系统中正在执行的各种进程的信息
* -a 显示当前终端运行的所有的进程信息
* -u 以用户的信息显示进程
* -x 显示后台运行进程的参数
* -ef 显示父进程的信息   
> ps -aux

名称|说明
-|-
USER|进程所有者
PID|进程ID
%CPU|占用的CPU使用率
%MEM|占用的内存使用率
VSZ|占用的虚拟内存大小
RSS|占用的内存大小
TTY|终端的次要装置号码 (minor device number of tty)
STAT|进程状态
START|启动进程的时间
TIME|进程消耗CPU的时间
COMMAND|命令的名称和参数

进程状态|说明
-|-
D|无法中断的休眠状态（通常为IO进程）
R|正在运行，在可中断队列中
S|处于休眠状态，静止状态
T|停止或被追踪，暂停执行
X|死掉的进程
Z|僵尸进程不存在但暂时无法消除
<|高优先级进程
N|低优先级进程
L|有记忆体分页分配并锁在记忆体内
s|进程的领导者（在它之下有子进程）
l|多进程的
+|位于后台的进程组

#### pstree 
查看进程之间的父子关系   
* -p 显示父 id
* -u 显示用户组
> pstree -pu

### 进程启动
#### ctrl+z  
将正在前台执行的命令放到后台，并且暂停
#### jobs   
查看当前后台运行的进程
> jobs
#### bg  
将一个在后台暂停的命令，变成继续执行；
如果后台中有多个命令，可以用bg %jobnumber将选中的命令调出。
%jobnumber是通过jobs命令查到的后台正在执行的命令的序号(不是pid)
> bg 1
#### fg
将后台中的命令调至前台继续运行；
如果后台中有多个命令，可以用 fg %jobnumber将选中的命令调出。
%jobnumber是通过jobs命令查到的后台正在执行的命令的序号(不是pid)
> fg 1
#### &  
用在一个命令的最后，可以把这个命令放到后台执行
#### nohup 
断开终端后仍然能够后台运行，但是属于没有控制终端的进程
> nohup java -jar demo.jar --server.port=10001 

### 进程终止
#### kill [PID]
默认终止信号(15)
> kill 86878
#### kill -2 [PID]
效果等同于在前台运行PID的进程时按下Ctrl+C键
> kill -2 86878
#### kill -9 [PID]
强制终止
> kill -9 86878



&nbsp;
# 防火墙操作
### 端口查询
netstat -ap|grep [端口号]

### 防火墙配置
启动
> systemctl start firewalld.service

重启
> systemctl restart firewalld.service

关闭
> systemctl stop firewalld.service

状态查询
> systemctl status firewalld.service

刷新配置
> firewall-cmd --reload  

列出开放端口号
> firewall-cmd --list-ports

列出所有配置
> firewall-cmd --list-all

新增开放端口
> firewall-cmd --zone=public --add-port=8080/tcp --permanent

移除开放端口
> firewall-cmd --zone=public --remove-port=10001/tcp --permanent

&nbsp;
# 安装操作

### 环境变量配置   
配置环境变量
> vim /etc/profile 

新增 java 环境变量   
> JAVA_HOME=/usr/java/jdk1.8.0_251-amd64   
export JAVA_HOME   
PATH=$JAVA_HOME/bin:$PATH   
export PATH   
CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/jre/lib/tools.jar   
export CLASSPATH

刷新配置
> source /etc/profile

### rpm
安装
> rpm -ivh jdk-8u251-linux-x64.rpm

检查 jdk 是否存在
> rpm -qa|grep jdk

卸载
> rpm -e --nodeps jdk1.8-1.8.0_251-fcs.x86_64

### tar
tar -zxvf .gz 解压文件
> tar -zxvf apache-tomcat-8.5.55.tar.gz

进入解压文件的 Bin 目录后可以直接操作
启动
> ./startup.sh

停止
> ./shutdown.sh

### yum
yum -y install 安装命令    
-y  所有的提示都为 y
> yum -y install gcc
