### 用户组操作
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
   
&nbsp;
### 用户操作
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

&nbsp;
### 权限修改
#### chown 更改文件属主
chown-R [属主名] [文件名]
> chown -R zlm filename
#### chgrp 更改文件属组
chgrp -R [属组名] [文件名]
> chgrp -R users filename
#### chmod 更改文件权限
chmod -R [文件或目录] 
> chmod 777 filename
#### 文件权限
owner/group/others read(4)/write(2)/execute(1)

&nbsp;
### 修改主机名
hostname [主机名]
> hostname sean