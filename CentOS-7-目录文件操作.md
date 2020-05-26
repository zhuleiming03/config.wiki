#### cd 切换目录  
cd [路径] 
> cd home
#### 路径
相对路径 ../（父目录）&ensp;./ （当前目录）  
绝对路径 /hmoe（以 / 开头）
#### li 列出目录
-a：all，查看全部文件，包含隐藏文件  
-l：列出所有的文件，包含文件的属性和权限，不含隐藏文件  
文件属性 | 文件连接数 | 属主名 | 属组名 | 大小 | 时间 | 文件名
#### 文件属性
文件属性（1+9）  
1：d（目录） l（链接） -（文件）  
9：属主名 | 属组名 | 其他用户组  
#### pwd 显示当前所在的目录  
#### mkdir 创建目录
-p：递归创建多级目录 
>mkdir -p one/two/three
#### rmdir 移除空目录
-p：循环删除目录 
> rmdir -p one/two/three
#### cp 复制目录
cp [被复制目录或文件] [目标目录] 
> cp javafx-src.zip ../zlm
#### rm 移除目录或文件
-f 忽略不存在的文件，不会出现警告，强制删除！  
-r 递归删除目录   
-i 删除询问是否删除   
> rm -i [目标目录或文件]
#### mv 移动文件或目录 
mv [被移动目录或文件] [目标目录]      
> mv javafx-src.zip zlm   

mv [被移动目录或文件] [新的目录名或文件名]    
> mv javafx-src.zip 123.zip        
 
-f 强制移动   
-u 只替换已经更新过的文件
#### chgrp 更改文件属组
chgrp -R [属组名] [文件名]
#### chown 更改文件属主
chown-R [属主名] [文件名]
#### chmod 更改文件权限
chmod -R [文件或目录] 
> chmod 777 filename
#### 文件权限
owner/group/others read(4)/write(2)/execute(1)
### 文件内容查看
* cat 由第一行开始显示文件内容
* tac 从最后一行开始显示，与 cat 相反
* nl 显示的时候，输出行号
* more 按页显示
* less 按页显示，可以先前翻页
* head 只看头几行
* tail 只看尾巴几行

