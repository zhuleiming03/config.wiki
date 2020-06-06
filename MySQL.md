
### Linux 安装教程

根据环境选择下载合适的数据库   
官方链接： https://dev.mysql.com/downloads/mysql/

检查 服务器上是否存在 mysql  
> rpm -qa | grep mysql
> whereis mysql

卸载 mariadb 会跟 mysql 冲突  
> rpm -e mariadb-libs-5.5.60-1.el7_5.x86_64 --nodeps

解压资源包 
> tar -xvf mysql-8.0.20-1.el7.x86_64.rpm-bundle.tar

按顺序安装 rpm    
* mysql-community-common-8.0.20-1.el7.x86_64.rpm
* mysql-community-libs-8.0.20-1.el7.x86_64.rpm
* mysql-community-client-8.0.20-1.el7.x86_64.rpm
* mysql-community-server-8.0.20-1.el7.x86_64.rpm
> rpm -ivh mysql-community-common-8.0.20-1.el7.x86_64.rpm

初始化 mysql
> mysqld --initialize

授权
> chown mysql:mysql /var/lib/mysql -R 

启动
> systemctl start mysqld

查看状态
> systemctl status mysql

查看root初始密码
> cat /var/log/mysqld.log | grep password 

使用root用户登录mysql ,并修改root用户密码
> mysql -u root -p   
> ALTER USER "root"@"localhost" IDENTIFIED BY "自己的密码";     
> FLUSH PRIVILEGES; #立即生效     

修改远程配置
> use mysql;      
> UPDATE USER SET HOST = '%' WHERE USER ='root';    
> ALTER USER 'root'@'%' IDENTIFIED BY 'password' PASSWORD EXPIRE NEVER; #更改加密方式    
> ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY '自己的密码'; #更新用户密码 （我这里为root ）    