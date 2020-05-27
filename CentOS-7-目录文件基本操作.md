#### cd 切换目录  
cd [路径] 
> cd home
#### 路径
绝对路径以 / 开头， 相对路径中用 .. 表示父目录，用 . 表示当前目录
> cd /hmoe   
> cd ../root
#### li 列出目录
-a：all，查看全部文件，包含隐藏文件  
> li -a

-l：列出所有的目录文件，包含目录文件的属性和权限，不含隐藏文件  
目录文件属性 | 文件连接数 | 属主名 | 属组名 | 大小 | 时间 | 文件名
> li -l

#### 文件属性
目录文件属性（1+9）  
第一个字符：d（目录） l（链接） -（文件）  
后九个字符三个一组（rwx）：属主名 | 属组名 | 其他用户组  
[ r ]代表可读(read)、[ w ]代表可写(write)、[ x ]代表可执行(execute)。如果没有权限，就会出现减号[ - ]而已
> dr-xr-xr-x
#### pwd 显示当前所在的目录  
> pwd
#### mkdir 创建目录
mkdir [目录名]
> mkdir test

-p：递归创建多级目录 
>mkdir -p one/two/three
#### rmdir 移除空目录
rmdir [目录名]
> rmdir test

-p：循环删除目录 
> rmdir -p one/two/three
#### touch 创建文件
touch [文件名] 文件不存在时创建文件
> touch file

touch [文件名] 文件存在时修改文件创建时间为当前系统时间
#### cp 复制目录
cp [options] [被复制目录] [目标目录]   
> cp file test

-r：递归持续复制，用於目录的复制行为；(常用)
> cp -r one test
#### rm 移除目录或文件
rm [options] [目标目录或文件]   
-f 忽略不存在的文件，不会出现警告，强制删除！  
> rm -f file

-r 递归删除目录   
> rm -r one

-i 删除询问是否删除   
> rm -i file   
#### mv 移动文件或目录 
mv [被移动目录或文件] [目标目录]      
> mv file test   

mv [被移动目录或文件] [新的目录名或文件名]    
> mv file newFile      
#### ln 链接
硬链接，源文件删除后依然优先，内容修改后，源文件和链接文件同步修改内容
> ln file f1

软连接，源文件删除后失效
> ln -s file f2