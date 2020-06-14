### 安装

分别按顺序安装 erlang 、socat 、rabbitmq
> rpm -ivh erlang-19.0.4-1.el7.centos.x86_64.rpm 

> rpm -ivh socat-1.7.3.2-5.el7.lux.x86_64.rpm

> rpm -ivh rabbitmq-server-3.6.15-1.el7.noarch.rpm 

修改 rabbitmq 配置
> vim /usr/lib/rabbitmq/lib/rabbitmq_server-3.6.15/ebin/rabbit.app

查找到 loopback_users 属性，并修改为[]
> \ loopback 

修改 {loopback_users, [<<"guest">>]}, 为 {loopback_users, []},

安装 rabbitmq_management 插件
> rabbitmq-plugins enable rabbitmq_management

修改端口号
> vim /etc/rabbitmq/rabbitmq.config


添加
> [{rabbit,[{tcp_listeners,[{"0.0.0.0",5672}]}]},{rabbitmq_management,[{listener,[{port,15672},{ip,"0.0.0.0"},{ssl,false}]}]}].

临时启动 rabbitmq
> /usr/lib/rabbitmq/bin/rabbitmq-server start

用户管理
> cd /usr/lib/rabbitmq/lib/rabbitmq_server-3.6.15/sbin

列出所有用户
> ./rabbitmqctl list_users

添加用户信息：
> ./rabbitmqctl add_user guest guest

添加用户角色：
> ./rabbitmqctl set_user_tags guest administrator

进入 rabbitMQ 管理页面 ip:15672 Admin 标签管理用户 

后台启动 
> /usr/lib/rabbitmq/bin/rabbitmq-server -detached