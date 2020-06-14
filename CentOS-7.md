[目录操作](#目录操作)
* [目录查看](#目录查看)
* [目录创建](#目录创建)
* [目录删除](#目录删除)
* [目录复制](#目录复制)
* [目录移动](#目录移动)

[文件操作](#文件操作)
* [文件属性](#文件属性)
* [文件创建](#文件创建)
* [文件删除](#文件删除)
* [文件复制](#文件复制)
* [文件移动](#文件移动)
* [文件重命名](#文件重命名)
* [文件查看](#文件查看)
* [文件编辑](#文件编辑)

[链接操作](#链接操作)

[权限操作](#权限操作)
* [用户组管理](#用户组管理)
* [用户管理](#用户管理)
* [权限修改](#权限修改)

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
### 目录查看

#### 路径
绝对路径以 / 开头， 相对路径中用 .. 表示父目录，用 . 表示当前目录

#### 切换目录  
cd [路径] 
> cd home

切换绝对路径
> cd /hmoe 

切换相对路径  
> cd ../root

#### 列出目录   
ls [options]   
-a：all，查看全部文件，包含隐藏文件  
> li -a

-l：列出所有的目录文件，包含目录文件的属性和权限，不含隐藏文件  
目录文件属性 | 文件连接数 | 属主名 | 属组名 | 大小 | 时间 | 文件名
> li -l

#### pwd 显示当前所在的目录  
> pwd

### 目录创建

#### mkdir 创建目录
mkdir [目录名]
> mkdir test

-p：递归创建多级目录 
>mkdir -p one/two/three

### 目录删除

#### rmdir 移除空目录
rmdir [目录名]
> rmdir test

rmdir -p [多级目录名] 
> rmdir -p one/two/three

删除指定目录下所有子目录    
rm -r [目录名]   
> rm -r one

### 目录复制
递归持续复制
cp -r [被复制的目录][目标目录]
> cp -r one test

### 目录移动    
mv [被移动目录或文件] [目标目录]      
> mv file test   

&nbsp;
# 文件操作
### 文件属性

目录文件属性（1+9）  
第一个字符：d（目录） l（链接） -（文件）  
后九个字符三个一组（rwx）：属主名 | 属组名 | 其他用户组  
[ r ]代表可读(read)、[ w ]代表可写(write)、[ x ]代表可执行(execute)。如果没有权限，就会出现减号[ - ]而已
> dr-xr-xr-x

### 文件创建

#### touch 创建文件
touch [文件名] 文件不存在时创建文件
> touch file

touch [文件名] 文件存在时修改文件创建时间为当前系统时间

### 文件删除

#### rm 移除目录或文件
rm [options] [目标文件]   
-f 忽略不存在的文件，不会出现警告，强制删除！  
> rm -f file

-i 删除询问是否删除   
> rm -i file  

### 文件复制
cp [options] [被复制文件] [目标目录]   
> cp file test

### 文件移动
mv [被移动文件] [目标目录]    
> mv file test

### 文件重命名
mv [目标文件] [重命名文件] 
> mv file newFile 

### 文件查看
#### cat 由第一行开始显示文件内容
> cat file
#### tac 从最后一行开始显示，与 cat 相反
> tac file
#### nl 显示的时候，输出行号
> nl file
#### more 按页显示
空格->翻页   
回车->向下移动一行  
:f->显示行号
> more file
#### less 按页显示，可以先前翻页
PgUp -> 翻前页   
PgDn -> 翻后页   
↑ -> 上移一行   
↓ -> 下移一行   
q -> 退出  
/  [查询文本]  enter -> 查找字符串 继续按 n 寻找下一个 
> less file
#### head 只看头几行
head -n [数量] [文件]
> head -n 3 file
#### tail 只看尾巴几行
head -n [数量] [文件]
> tail -n 4 file

### 文件编辑

#### echo 添加字符串
> echo "hello word" >> file

#### vim 标记器
#### 模式切换
用户刚刚启动 vi/vim，便进入了命令模式。此状态下敲击键盘动作会被Vim识别为命令，而非输入字符。比如我们此时按下i，并不会输入一个字符，i被当作了一个命令。   
* i （命令模式 -> 输入模式）
* ESC （输入模式 -> 命令模式）
* :（命令模式 -> 底线模式）

#### 命令模式：
* i 切换到输入模式，以输入字符。
* : 切换到底线命令模式，以在最底一行输入命令。 
* x 删除当前光标所在处的字符。
* :q 退出
* :wq 保存退出

#### 输入模式
在输入模式中，可以使用以下按键：
* 字符按键以及Shift组合，输入字符
* ENTER，回车键，换行
* BACK SPACE，退格键，删除光标前一个字符
* DEL，删除键，删除光标后一个字符
* 方向键，在文本中移动光标
* HOME/END，移动光标到行首/行尾
* Page Up/Page Down，上/下翻页
* Insert，切换光标为输入/替换模式，光标将变成竖线/下划线
* ESC，退出输入模式，切换到命令模式

#### 底线命令模式
* q 退出
* w 保存

&nbsp;
# 链接操作
硬链接，源文件删除后依然优先，内容修改后，源文件和链接文件同步修改内容
> ln file f1

软连接，源文件删除后失效
> ln -s file f2

&nbsp;
# 权限操作

### 用户组管理

#### 查看用户组
> cat /etc/group

组名 : 口令 : 组标识号 : 组内用户列表  
> test : x : 1001 : 

"组名"是用户组的名称，由字母或数字构成。与/etc/passwd中的登录名一样，组名不应重复。  
"口令"字段存放的是用户组加密后的口令字。一般Linux 系统的用户组都没有口令，即这个字段一般为空，或者是X。  
"组标识号"与用户标识号类似，也是一个整数，被系统内部用来标识组。   
"组内用户列表"是属于这个组的所有用户的列表/b]，不同用户之间用逗号(,)分隔。这个用户组可能是用户的主组，也可能是附加组。
#### 新增用户组
groupadd 用户组
> groupadd user

groupadd -g 用户组
> groupadd -1001 test
#### 删除用户组
groupdel 用户组
> groupdel user
#### 修改用户组
groupmod 用户组 （修改组标识号）
> groupmod -g 1002 test

### 用户管理

#### 查看用户
> cat /etc/passwd

用户名 : 口令(X) : 用户标识号 : 组标识号 : 注释性描述 : 主目录 : 登录 shell
#### 新增用户
新增用户及对应的组和主目录    
useradd 用户名
> useradd sean

* -d 指定主目录
> useradd sean -d /home/123
  
* -m 指定主目录，不存在则创建
> useradd sean -d /hmoe/234 -m

* -g 指定用户组  
useradd -g 用户组 用户名  
> useradd -g users sean
#### 删除用户
删除用户及对应的组   
userdel 用户名
> userdel sean

删除用户、组、主目录   
userdel -r 用户名  
> userdel -r sean
#### 密码设置
passwd 选项 用户名
* -l 锁定口令，即禁用账号。
> passwd -l sean
* -u 口令解锁。
> passwd -u sean
#### 切换用户
su 用户名
> su zlm

退出切换
> exit

### 权限修改

#### chown 更改文件属主
chown-R [属主名] [文件名]
> chown -R zlm filename
#### chgrp 更改文件属组
chgrp -R [属组名] [文件名]
> chgrp -R users filename
#### chmod 更改文件权限
chmod 权限值 [文件或目录] 
> chmod 777 filename
#### 文件权限
owner/group/others read(4)/write(2)/execute(1)



&nbsp;
# 磁盘操作
#### 磁盘空间容量查询
> df -h
#### 当前目录容量查询
检查当前目录下各个文件所占容量
> du -h

检查根目录下每个目录所占容量     
> du -sm /home/* -h

> du -sh *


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
